# Introduction

This document is meant to facilitate development of the `reduce_sum` command, which provides a general facility for running the sum reduce operation over elements created by evaluating a user provided function on a potentially large set of items. The key benefit of using the new command is parallel evaluation with the Intel TBB for the cases of primitive evaluation or reverse mode autodiff.

The targeted usage in a Stan user program is conceptually like:

```stan
functions {
   real user_lpdf(int start, int end, real[] sub_slice, real[] shared_arg1, ..., int[] shared_argN) {
      // calculate the lpdf for the sub-slice of data given in sub_slice
      // the shared arguments can be subsetted according to start and end index
      // for example, if only group means of subsets of the data are needed as given by start...end
      return slice_lpdf;
   }
}
...

model {
   target += reduce_sum(user_lpdf, sliced_argument, shared_arg1, ..., shared_argN);
   // the above is equivalent to
   // target += user_lpdf(1, size_of(slice_argument), sliced_argument, shared_arg1, ..., shared_argN);
}
```

The exact slicing is not controlled by the user, but instead by the Intel TBB scheduler which controls what chunks of works are being executed.

For the discussion describing how this design evolved, see [Parallel autodiff v3](https://discourse.mc-stan.org/t/parallel-autodiff-v3/12474).

# Stan Language

The `reduce_sum` targets the Stan signatures as

```stan

// f is the reducer function
real f(int start, int end, sliced_type sub_slice_container, ...);

// parallel reduce
real reduce_sum( (int, int, sliced_type, ...):real f, int grainsize, sliced_type large_container, ...);

```

So the user passes in a reducer function `f`, a grainsize (telling the TBB what is a sensible blocking size),  a large container over which the reduce is performed and shared arguments of any Stan admissible type. Currently the restriction used for the `slice_type` is that it must be an array which may contain any other type. So these are admissible for the `sliced_type`:

- `real[num_jobs]`
- `int[num_jobs]`
- `real[num_jobs,nested_dimension]`
- `matrix[rows, cols][num_jobs]`
- `vector[rows][num_jobs]`
- `row_vector[cols][num_jobs]`

Thus we allow about anything for the `slice_type`, but excluding `vector`, `row_vector` or `matrix`.

The shared arguments in `...` can be arbitrary many and these can be of any type.

# Example Stan Program

Here is an example Stan program which performs inference for a hierarchical Poisson model. The program simulates its own data and calculates the likelihood with different ways of parallelism which is control by the `method` switch part of the data:

- `method=0`: Using parallel reduce TBB with given grainsize
- `method=1`: Using reduce function without parallelization
- `method=2`: Using parallel grouped reduce TBB with grainsize. This version is more efficient than method 0, but a bit more cumbersome to read.
- `method=3`: Using grouped reduce function without parallelization
- `method=4`: Using map_rect
- `method=5`: Simple serial evaluation

Note that the grainsize is a tuning parameter for the Intel TBB which controls the minimal chunking size.

Example files:

- [poisson-hierarchical-scale-v3C.stan](https://discourse.mc-stan.org/uploads/short-url/g6RUQrdBWInzOmLxC65Yr5pT8na.stan)
- [user_header.hpp](https://discourse.mc-stan.org/uploads/short-url/dOoyisT316QLF9gLoiIedeekTur.hpp)

# Things Left Todo

Warning: Starting from here this wiki page is outdated as Ben refactored the code massively.

At the moment the prototype lacks some generality in terms of what types can be processed. This is due to not general enough meta programs. However, the code itself should work for any types. It can easily be that some meta programs already exist somewhere in Stan Math which I am not aware of.

- `value_type<T>`: This meta program needs improvement. It's intended behavior is to return the type `T` in the same structure as given, but `var` should be replaced with `double` (and `int` should stay `int`. Examples:
   * `T=var` => `value_type<T>::type = double`
   * `T=std::vector<var>` => `value_type<T>::type = std::vector<double>`
   * `T=std::vector<std::vector<var>>` => `value_type<T>::type = std::vector<std::vector<double>>`
   * etc.

- `instantiate_from_value`: This function needs to be generalized and work such that if given as argument `const value_type<T>::type& value` it is expected to return a newly instantiated copy as the original type `T`. So a few examples:
   * `T=var` => its value is a `double` and we return a `var` which is initialized to the value given as argument
   * `T=std::vector<var>` => its value is a `std::vector<double>` and we return a `std::vector<var>` which is initialized to the values given as vector argument
   * `T=std::vector<std::vector<var>>` => its value is a `std::vector<std::vector<double>>` and we return a `std::vector<std::vector<var>>` which is initialized to the values given as vector of vector argument

- generalise the input types of the shared arguments to be any type, i.e. to remove the restriction that things need to be arrays

- `local_operands_and_partials<T>` should be implemented in two flavors:
   * if `is_constant<T>` is true, then the implementation can leverage that the operand is not being autodiffed against
   * otherwise the implementation needs to carefully manage local copies as done in the code

- generalise the code to use `...` parameter packs to allow for a flexible number of arguments

The basic structure is already in a good shape, I think.
