The message passing interface (MPI) allows the exchange of messages between different processes. Since each process is *independent* of the others we can run autodiff (AD) in a parallel manner as the AD tape is accessed within each process in the usual serial and synchronized manner which is required by `stan-math`'s AD design.

# Requirements

The target audience for MPI are large computer clusters which have commonly a base MPI installation available. For users seeking parallelism on a single computer the threaded parallelism approach is preferable for ease of use and better performance.

The base MPI installation provides the command line tools
+ `mpicxx`: The recommended  compiler command to use when building any MPI application.
+ `mpirun`: Wrapper binary used to start a MPI enabled binary on a given machine.

Currently Stan supports MPI on macOS and Linux while Windows is not supported. For macOS and Linux any MPI base installation is supported which works with `boost.mpi`. However, `stan-math` testing is only performed with the `mpich` base MPI distribution. For macOS macports or homebrew have a `mpich` package is available. For Linux `mpich` (or `openmpi`) should be available through the package manager of your distribution.

Note that Stan builds it's own `boost.mpi` & `boost.serialization` libraries and installs these into it's lib sub-folder. Should the OS provide these boost libraries and there is a need to use them, then the build system needs to be adjusted for this (through `make/local`). By default both libraries are build using `boost.build` which should recognize the base MPI system available.

# Building `stan-math` with MPI

A working base MPI installation (`mpirun` & `mpicxx`) is required for Stan's MPI facilities. Stan uses the `boost.mpi` library to interface with the low-level C-library MPI base system. The `boost.mpi` furthermore depends on the `boost.serialization` library which is build automatically. To activate MPI for Stan please proceed as follows:

0. Ensure that a base MPI installation is available and accessible on the system. See the [instructions from `boost.mpi`](http://www.boost.org/doc/libs/1_66_0/doc/html/mpi/getting_started.html#mpi.mpi_impl) for help on ensuring that the base MPI system works. Stan's tests are executed using the `mpich` distribution, but any other base MPI installation compatible with `boost.mpi` should work.  
**On a cluster system:** Please ask your administrator for details on how to compile, execute & submit MPI applications.  
**For non-cluster users:** In case you would like to install MPI on your system you may obtain `mpich` from macports or homebrew on macOS while on Linux the package distribution system of your system should have pre-built packages available. 
1. Put `STAN_MPI=true` into the `make/local` file.
2. Put `CC=mpicxx` into the `make/local` file. Alternatively, the user may specify the compiler to use with all compiler and linker options needed to build a MPI enabled binary (the command `mpicxx -show` displays for `mpich` what is executed / `openmpi` uses `mpicxx -show-me`).

Once `STAN_MPI` and the compiler is set accordingly, then Stan will automatically build MPI enabled test binaries. Note that the `boost.mpi` and `boost.serialization` library are build and linked against dynamically. In order to make it easy to use these libraries the paths for the dynamic libraries are hard-coded into the generated binaries. The `-rpath` option of the linker is used to achieve this. While this works out of the box on Linux, a few additional steps are needed on macOS during library building which are all handled in full automation by the makefiles.

# How to run MPI tests in `stan-math`

All units tests in `stan-math` are run in MPI mode with the `mpich` base installation on the Jenkins machine. Once MPI is enabled as described above, the `runTests.py` script will run all tests in an environment which resembles a MPI run. There are two types of tests:

- conventional tests: This includes all unit tests which do not use any MPI parallelism. In order to run these tests in a MPI like way we compile these with the `mpicxx` command and execute them with the `mpirun` run command. However, we explicitly disable for these serial tests the use of multiple processes. That is, the `runTests.py` script executes the tests with `mpirun -np 1 test/unit/.../.../some_test`. Starting up multiple threads for serial only tests would lead to race conditions since these codes are not prepared for parallelism.

- dedicated MPI tests: All tests matching the regular expression `*mpi_*test.cpp` will be executed by `runTests.py` with `mpirun -np #CPU test/unit/.../.../some_mpi_test.cpp` and #CPU will be set to the same argument as given to the `-j` option of `runTests.py`, but it will use at least 2 processes. This is to ensure that the MPI tests are actually run with multiple processes in parallel to emulate behavior under MPI execution. Note that `mpirun` is usually configured to disallow #CPU to exceed the number of physical CPUs found on the machine. 

To illustrate what is happening let's consider two examples (assuming MPI is enabled as described above):

- conventional test:
```
./runTests.py test/unit/math/prim/mat/functor/map_rect_test.cpp
# => compilation with mpicxx
# => execution with mpirun using a single process
# mpirun -np 1 test/unit/math/prim/mat/functor/map_rect_test
```

- dedicated MPI test:
```
./runTests.py test/unit/math/prim/arr/functor/mpi_cluster_test.cpp
# => compilation with mpicxx
# => execution with mpirun using at least two processes
# mpirun -np 2 test/unit/math/prim/arr/functor/mpi_cluster_test

./runTests.py -j8 test/unit/math/prim/arr/functor/mpi_cluster_test.cpp
# => compilation with mpicxx
# => execution with mpirun using 8 processes
# mpirun -np 8 test/unit/math/prim/arr/functor/mpi_cluster_test
```