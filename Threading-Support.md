By default the `stan-math` library is not thread safe which is due to the requirement that the autodiff stack uses a global autodiff tape which records all operations of functions being evaluated. Starting with version 2.18 of `stan-math` threading support can be switched on using the compile-time switch `STAN_THREADS`. Defining this variable at compile time can be achieved by adding to `make/local`
```
CXXFLAGS += -DSTAN_THREADS
```
Once this is set `stan-math` will use the C++11 `thread_local` facility such that the autodiff stack is maintained per thread and not anymore globally. This allows the use of autodiff in a threaded application as this enables the calculation of the derivatives of a function inside a thread (the function itself may not use threads). Only if the function to be evaluated is composed of independent tasks it maybe possible to evaluate derivatives of a function in a threaded approach. An example of a threaded gradient evaluation is the forthcoming `map_rect` function in `stan-math`.

# Requirements

Threading support requires a fully C++11 compliant compiler which has a working `thread_local` implementation. Below you find for each operating system what is known to work. Known to work configurations refers to run successfully by developers.

The compiler support for the C++11 `thread_local` keyword for the major open-source compilers is available since these versions:

- GNU g++ 4.8.1, [see here](https://gcc.gnu.org/projects/cxx-status.html)
- clang++ 3.3, [see here](https://clang.llvm.org/cxx_status.html)  
  Note: clang + linux long had issues with `thread_local` which should be fixed with clang >=4.0

## Mac OS X

Known to work:
- macOS R toolchain, clang 4, [see here](https://github.com/coatless/r-macos-rtools)
- Apple's clang 9.1.0 (Xcode 9.1) on macOS High Sierra
- g++ 6.4.0 from macports

Should work:
- Apple's clang compilers support the `thread_local` keyword since Mac OS Sierra (Xcode 8.0)

## Linux

Known to work:
- GNU g++ 4.9 - this configuration is also tested

With `clang` on linux there are issues during the linking step of programs which happens on old distributions like ubuntu trusty 14.04 (the 16.04 LTS is fine). A solution can be [found here.](https://stackoverflow.com/questions/29322666/undefined-reference-to-cxa-thread-atexitcxxabi-when-compiling-with-libc#30437761) It is likely that clang 4.0 *if used with libc++ 4.0* will work just fine, but developers have not yet confirmed this.

# Windows

The RTools with GNU g++ 4.9.1 should support the `thread_local` keyword, but no developer has yet run this configuration.

# Developer Notes

For `g++` it should be admissible to use the `-fno-extern-tls-init` option which should reduce the overhead due to the use of a `thread_local` variable (the AD stack is only accessed within the translational unit defining it). Needs investigation.