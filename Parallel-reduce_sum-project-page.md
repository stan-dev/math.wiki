# Introduction

This document is meant to facilitate development of the `reduce_sum` command, which provides a general facility for running the sum reduce operation over elements created by evaluating a user provided function on a potentially large set of items. The key benefit of using the new command is parallel evaluation with the Intel TBB for the cases of primitive evaluation or reverse mode autodiff.

The targeted usage in a Stan user program is conceptually like:

```stan
functions {
   real user_lpdf(int start, int end, real[] sub_slice,
                 real[] shared_arg1, ..., int[] shared_argN) {
      // calculate the lpdf for the sub-slice of data given in
      // sub_slice;  shared arguments can be subsetted according to start
      // and end index;  for example, if only group means of subsets
      // of the data are needed as given by start...end
      return slice_lpdf;
   }
}
...

model {
   target += reduce_sum(user_lpdf, sliced_argument,
                        shared_arg1, ..., shared_argN);
   // the above is equivalent to
   // target += user_lpdf(1, size_of(slice_argument), sliced_argument,
   //                     shared_arg1, ..., shared_argN);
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
real reduce_sum(real(int, int, sliced_type, ...) f,
                int grainsize, sliced_type large_container, ...);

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

- [poisson-hierarchical-scale-v3F.stan (3.8 KB)](https://discourse.mc-stan.org/uploads/short-url/5sIf2mv18iir6bLjEwxluPlXJru.stan)
- [parallel_reduce-v3F.hpp (3.0 KB)](https://discourse.mc-stan.org/uploads/short-url/5hKzxFfjOZG9cyX3Jz09olvCPjO.hpp)

# Things Left Todo

Add the stanc3 interface so we can test this in a larger setting
