**WARNING**: This framework is scheduled to be replaced by [a new framework](https://github.com/stan-dev/math/wiki/Automatic-Differentiation-Testing-Framework).

# Autodiff Testing Framework

Stan's autodiff testing framework currently tests scalar functions at all orders of autodiff.  The longer term plan is to extend it to matrix functions and then distributions.  There is an independent vectorization testing framework that is used for all of the scalar functions that are automatically vectorized.  That framework and this framework should be unified.

## How to use the framework

This will be easiest to explain via example, which will be carried out for `codoperator*(real, real)`, i.e., scalar multiplication.

The test for binary scalar multiplication may be found in

`test/unit/math/mix/core/operator_multiplication_test.cpp`

The contents of this file are just an include, class definition, and test invocation:

```
#include <test/unit/math/mix/mat/util/autodiff_tester.hpp>

struct op_multiplication_f {
  template <typename T1, typename T2>
  static typename boost::math::tools::promote_args<T1, T2>::type apply(
      const T1& x1, const T2& x2) {
    return x1 * x2;
  }
};

TEST(mathMixCore, operatorMultiplication) {
  stan::math::test::test_common_args<op_multiplication_f, false>();
}
```

Only the single include is necessary because it includes the entire testing framework and includes the entire math library through `mix/mat.hpp`.  Thus functions will only be tested if they are exposed through the appropriate headers (`mix/mat.hpp` includes all of the other external headers).

The structure defines a static function `apply()` that is templated in both of its arguments independently.  The arguments are passed by constant reference. Boost's promotion mechanism determines the scalar type of the result.  Otherwise, the function body just delegates to the function being tested, here `operator*()` as applied to scalars.

The final block of code invokes the test.  The argumens to `TEST` are just two names, which can be anything, but are conventionally named after the test directory (`math/mix/core`) and file name (`operator_multiplication`).  The body of the test invokes the templated test runner `test_common_args`.  There are no arguments---the two template arguments fully determine its behavior.  The first template argument is the name of the structure used to expose the function as a static `apply()` function, here `op_multiplication_f`, which will pick out the static class template function `op_multiplication_f::apply()`.  The second template argument is the boolean `false`, which indicates that the function being tested is not a comparison operator;  comparison operators have distinct behavior due to their boolean rather than continuous returns.  

#### What gets tested

When the test is invoked, it runs through a battery of tests that instantiate three orders of autodiff in five distinct configurations covering three orders of autodiff:

* first-order: reverse (`var`), forward (`fvar<double>`)
* second-order: forward in forward (`fvar<fvar<double>>`), reverse in forward (`fvar<var>`)
* third-order: reverse in forward in forward (`fvar<fvar<var>>>`)

Each of these orders is *tested against the* `double` *behavior*:

* value is the same for `double` and autodiff arugments
* exceptions are thrown for the same situations for `double` and autodiff arguments
* derivatives match to a few decimal places for finite differences of the `double` version and autodiff

*Warning:* The **`double` instantiation is not tested** by the framework.  The `double` behavior must either be tested independently in the `test/unit/prim/scal` directory if it is not a function built into the language (like `operator*`) or standard library (like `exp()`). 
