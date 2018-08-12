By default the `stan-math` library is not thread safe which is due to the requirement that the autodiff stack uses a global autodiff tape which records all operations of functions being evaluated. Starting with version 2.18 of `stan-math` threading support can be switched on using the compile-time switch `STAN_THREADS`. Defining this variable at compile time can be achieved by adding to `make/local`
```
CXXFLAGS += -DSTAN_THREADS
```
Once this is set `stan-math` will use the C++11 `thread_local` facility such that the autodiff stack is maintained per thread and not anymore globally. This allows the use of autodiff in a threaded application as this enables the calculation of the derivatives of a function inside a thread (the function itself may not use threads). Only if the function to be evaluated is composed of independent tasks it maybe possible to evaluate derivatives of a function in a threaded approach. An example of a threaded gradient evaluation is the forthcoming `map_rect` function in `stan-math`.

In addition to making `stan-math` thread safe this also turns on parallel execution support of the `map_rect` function. Currently, the maximal number of threads being used by the function is controlled by the environment variable `STAN_NUM_THREADS` at runtime. Setting this variable to a positive integer number defines the maximal number of threads being used. In case the variable is set to the special value of `-1` requests that as many threads as physical cores are being used. If the variable is not set a single thread is used. In version 2.18 any illegal value (not an integer, zero, other negative) will turn off the use of multiple threads. In future versions illegal values will cause an exception to be thrown.

# Requirements

Threading support requires a fully C++11 compliant compiler which has a working `thread_local` implementation. Below you find for each operating system what is known to work. Known to work configurations refers to run successfully by developers.

The compiler support for the C++11 `thread_local` keyword for the major open-source compilers is available since these versions:

- GNU g++ 4.8.1, [see here](https://gcc.gnu.org/projects/cxx-status.html); please also add `-pthreads` to the `CXXFLAGS` variable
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

## Windows

Known NOT to work:
- RTools for Windows with GNU g++ 4.9.1 compiles all code of a Stan program when threading is turned on, but the generated program terminates without sampling.

RTools for Windows is currently being upgraded and we hope that a future version based on newer compilers will work fine.

#### MingW-w64 toolchain with the conda package manager

Following notes describe the process of installing MingW-w64 compiler toolchain with the conda package manager. For conda see https://conda.io/docs/

##### 1. Install the conda package manager

At first, the user needs to download and install conda package manager. This can be done by installing either the Anaconda distribution or the Miniconda package.

https://www.anaconda.com/download/

https://conda.io/miniconda.html

At setup, there is an option to add conda to the PATH and if user wants to use conda from the cmd.exe this needs to be selected. Other way to enable conda on cmd.exe is to run `activate.bat` script in the conda installation location.

    # e.g.
    C:\Users\username\miniconda3\Scripts activate base

To see different environments run:

    conda env list

##### 2. Create conda virtual environment [OPTIONAL]

The second step is optional but recommended. This step creates an independent conda virtual environment.

    conda create -n cmdstan
    
    # activate conda virtual environment
    # following step needs to be done every time one opens cmd.exe
    conda activate cmdstan

##### 3. Install C++ compiler and gnu findutils.

    conda install m2w64-toolchain m2-findutils -c msys2

m2w64-toolchain will contain a set of unix building tools; e.g. `gcc`, `g++` and `make`. The installed `make` is named as `mingw32-make`. This package will also contain `winpthreads` which enables posix threading on Windows.
The findutils fix the error that comes from the default `find.exe`, which is a Windows tool and not compatible with make.

After this, the user has a working C++ compiler.

To enable C++ exception handling user needs to add `-fexceptions` flag to `make/local` file. `-DSTAN_THREADS` can be added at the same step.

    CXXFLAGS += -fexceptions
    CXXFLAGS += -DSTAN_THREADS

After this user can go forward with the other instructions.

    cd cmdstan_path
    mingw32-make build -j4