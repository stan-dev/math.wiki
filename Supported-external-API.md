Here are the parts of the Math library that we regularly use and test and consider to be "supported."

1. The Math Library headers (akin to C++ Standard Library headers) accessed via `stan/math.hpp`
2. All math-related classes and functions (e.g. `stan::math::var` and `lgamma`)
3. How we call (reverse-mode) automatic differentiation (via the functionals `gradient` and `jacobian` found in  `rev/mat/functor/` followed by `recover_memory()`).
4. [These compilers and OSes.](https://github.com/stan-dev/stan/wiki/Supported-C---Compilers-and-Language-Features)
5. Single-threaded, or parallelism via `map_rect`.

References:

0. https://discourse.mc-stan.org/t/what-is-the-supported-external-api-of-the-math-library/7438