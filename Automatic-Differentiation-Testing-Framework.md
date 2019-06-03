## WORK IN PROGRESS

**WARNING:** *This wiki describes work in progress on branch:* `feature/0051-ad-test-framework`.

The plan is to have this new framework replace two of the three existing frameworks:  the one used for vectorized function testing and the one used for the core mix tests (it is not addressing the probability function tests).  The design of the new framework is more closely related to the core mix tests, only (a) generalized to vectorized tests, (b) generalized to multivariate output, and (c) usable directly with lambdas rather than requiring hand-built static functor-like classes.

###  Overview

The automatic differentiation testing framework tests the value and derivatives (up to third order) of a function against results derived from the primitive implementation with finite differences.  All that needs to be provided is a working primitive implementation and the inputs to test.

Derivatives are tested with respect to 

* all automatic differentiation variables up to third order: 
    - first order: `var` (gradient), `fvar<double>` (directional derivative)
    - second order: `fvar<var>` (Hessian), `fvar<fvar<double>>` (Hessian-vector product)
    - third order: `fvar<fvar<var>>` (gradient of Hessian)

* all possible output values for functions with multivariate outputs,

* all possible combinations of argument instantiations with primitive and automatic differentiation variables, and

* up to three levels of container nesting for elementwise vectorized functions.

Exceptions are tested insofar as if one call throws an exception, they must all throw an exception. That is, each autodiff call must throw exceptions for the same argument values as the primitive implementation.

### Scope of tests

The framework can test unary and binary functions with any of the following input and output types.  (If need arises, it'll be easy to extend at least to ternary and quaternary functions and outputs consisting of tuples or sparse matrices.)

Stan-relevant basic types that can be handled by the testing framework include the C++ types

* `int`: integer
* `double`: double-precision floating point
* `Eigen::Matrix<double, -1, 1>`: column vector
* `Eigen::Matrix<double, 1, -1>`: row vector
* `Eigen::Matrix<double, -1, -1>`: matrix

and for any type `T`, also

* `std::vector<T>`: array of elements of type `T`

### Examples

#### Example: matrix inverse (unary function)

Let's start by seeing how to test matrix inverse.  In Stan, that's a unary function `inverse` that takes a matrix input and returns a matrix output.

```
Matrix<T, -1, -1> inverse(const Matrix<T, -1, 1>& a);
```

We'll need to include the test framework (which includes both the Google test framework and all of the Stan math library).  Each test is scoped within a Google test framework `TEST` macro.  Thus all of our test files will look like this:

```
#include <test/unit/math/test_ad.hpp>

TEST(test_name, subtest1_name) {
  ... first test goes here...
}

TEST(test_name, subtest2_name) {
  ... second test goes here...
}

... more tests may follow ...
```

If there is more than one test, there will be more than one `TEST` macro invocation, each with a unique combination of test name and subtest name.

The body of a test will define a polymorphic functor to test, then a sequence of arguments to test with thest framework.  Although a functor is necessary in order for there to be a single type encapsulating all possible overloads, it can be a simple closure.

Here's what the first test looks like for `inverse`, repeating the macro wrapper and include

```
#include <test/unit/math/test_ad.hpp>

TEST(inverse, two_by_two) {
  auto inverse_functor = [ ] (const auto& u) {
    return stan::math::inverse(u);
  };

  Eigen::MatrixXd x(2, 2);
  x << 1.9, 0.3,
       0.3, 1.7;

  stan::test::expect_ad(inverse_functor, x);
}
```

That's it.  The `inverse_functor` is defined using a lambda (with no closure --- the `[ ]` bit) taking a `const auto&` argument and returning the result of applying `stan::math::inverse`.  Generic lambdas are a C++14 feature (in `-std=c++1y` for the compiler).  They're convenient here because they define a polymorphic functor defined for any argument for which the body is defined, which here means any argument `u` for which `stan::math::inverse(u)` is defined.  

The second bit of the code defines the Matrix to test, here an invertible positive-definite matrix with first row `[1.9  0.3]` and second row `[0.3  1.9]`.  

The final bit of the code simply invokes the test framework for the functor and argument(s) being tested.  The `expect_ad` function is both variadic and overloaded to deal with arbitrary Stan-relevant input and output types.  

#### Example 2: Binary Function (multiply matrix/scalar)

Binary functions are handled the same way as unary functions.  The framework tests all combinations of input autodiff types, e.g., `f(double, var)`, `f(var, double)`, and `f(var, var)` for testing reverse-mode instantiations.  When there is more than one autodiff variable argument, all autodiff arguments must be of the same type.  

```
#include <test/unit/math/test_ad.hpp>

TEST(multiply_matrix_scalar, test1) {
  auto g = [ ] (const auto& u, const auto& v) {
    return stan::math::multiply(u, v);
  };

  Eigen::MatrixXd x(2, 3);
  x << 1, 2, 3, 4, 5, 6;
  double y = -3;
  stan::test::expect_ad(g, x, y);

  double y2 = std::numeric_limits<double>::quiet_NaN();
  stan::test::expect_ad(g, x, y2);
}
```

The lambda here abstracts two arguments to which it applies the `multiply` function.  There are two tests.  Here The first takes `y = -3` and the second `y = NaN`.  

#### Example 3: vectorized unary scalar function

Most of the unary scalar functions in Stan are vectorized in that they can be applied elementwise to any container type. 

The only difference in calls is that the `expect_ad_vectorized` function is used in place of `expect_ad`.  The `log10` function is vectorized to operate elementwise, and the following code will test it.

```
#include <test/unit/math/test_ad.hpp>

TEST(test_unit_math_test_ad, expect_ad_vectorized) {
  auto g = [ ] (const auto& u) { 
    return stan::math::log10(u); 
  };

  stan::test::expect_ad_vectorized(g, 3.2);  // finite return
  stan::test::expect_ad_vectorized(g, 0);  // infinite return
  stan::test::expect_ad_vectorized(g, -1.7);  // NaN return
} 
```


