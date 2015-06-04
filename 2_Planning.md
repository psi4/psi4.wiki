



#### How to fix ``RuntimeError: value for ERI`` error

You will need to rebuild the code. Start with a fresh $objdir and adjust ``N`` in ``setup --max-am-eri`` according to [here](2_Planning#how-to-configure-code-to-use-high-angular-momentum-basis-sets)



Tools and Dependencies for Building Psi4 Core
---------------------------------------------

* [C++ Compiler](9_CXX)

* [F77 Compiler](9_Fortran)

  * only used to determine the symbol-naming convention for BLAS and LAPACK libraries
  * optional for Mac OS X

* Optimized [BLAS and LAPACK libraries](9_BlasLapack) (preferably NOT one supplied by a standard
  Linux distribution)

* Selected [Boost libraries](9_Boost) (1.55 or higher; optional in that bundled with Psi4 distribution)

* [Python interpreter and corresponding developer libraries](9_Python) (2.6 or higher; Psi4 is Python3 compatible)

* [CMake](9_CMake) (3.0 or higher)

* System utilities

  * GNU make
  * GNU install
  * POSIX threads (Pthreads) library

---

Available Add-Ons and their Dependencies
----------------------------------------

* Psi4 Testing

  * [CTest](9_CTest)
  * Perl (for some coupled-cluster tests) <http://perl.org>

* Psi4 Documentation (available pre-built at http://www.psicode.org/psi4manual/master/index.html)

  * LaTeX <http://latex-project.org>
  * Sphinx (1.1 or higher) <http://sphinx-doc.org>
  * dvipng (for LaTeX math in html) <http://savannah.nongnu.org/projects/dvipng>
  * Perl (for some auto-documentation scripts) <http://perl.org>

* [ERD](9_ERD) (in place of LibInt) [_what is this?_](http://psicode.org/psi4manual/master/erd.html)

  * [Fortran Compiler](9_Fortran)

* [PCMSolver](9_PCMSolver) [_what is this?_](http://psicode.org/psi4manual/master/pcmsolver.html)

  * [Fortran Compiler](9_Fortran)
  * [Zlib Library](9_ZLib)

* [CheMPS2](9_CheMPS2) [_what is this?_](http://psicode.org/psi4manual/master/chemps2.html)

  * [GSL Library](9_GSL)
  * [HDF5](9_HDF5)

---



For Ubuntu users, you will need the following packages installed:
gfortran [for linking to BLAS/LAPACK], g++, autoconf, python-dev 



---
### How to configure code to use high angular momentum basis sets

The LibInt integral code handles arbitrary order angular momentum, but compiling that is prohibitive. The default of ``5`` is generally good. ``6`` has met all of a research group's needs for years. ``4`` is handy for quickly testing other parts of the build.

* ######Build with Higher Angular Momentum

    ```
    setup --max-am-eri 6
    ```

* ###### Relevant ``setup`` Options:

    ```
    --max-am-eri MAX_ANGULAR_MOMENTUM
                                            The maximum angular momentum level (1=p, 2=d, 3=f,
                                            etc.) for the libint and libderiv packages. Note: A
                                            value of N implies  a maximum first derivative of N-1,
                                            and maximum second derivative of N-2. [default: 5]
    ```

* ###### Relevant ``cmake`` Options:

    ```
    -DLIBINT_OPT_AM=MAX_ANGULAR_MOMENTUM    -Maximum angular momentum level
    ```

---
### How to see what build configuration options are available

Run ``./setup --help`` to get the summary below (ca. June 2015) and more.

    >>> cd $top-level-psi4-dir
    >>> ./setup --help
    usage: setup [-h] [--cc STRING] [--cxx STRING] [--fc STRING]
             [--max-am-eri MAX_ANGULAR_MOMENTUM]
             [--type [{release,debug,profile}]] [--prefix PATH] [--show]
             [--cmake STRING] [--boost-incdir PATH] [--boost-libdir PATH]
             [--python PYTHON] [--mpi] [--sgi-mpt] [--omp]
             [--mkl [{sequential,parallel,cluster}]]
             [--blas [{auto,builtin,none,/full/path/lib.a}]]
             [--lapack [{auto,builtin,none,/full/path/lib.a}]] [--accelerate]
             [--cray] [--csr] [--scalapack] [--scalasca] [--cxx11 [{on,off}]]
             [--plugins [{on,off}]] [--suffix STRING] [--check] [--memcheck]
             [--coverage] [--static] [--unit-tests] [--vectorization]
             [-D STRING] [--host STRING] [--generator STRING] [--timings]
             [--asan | --msan | --tsan | --ubsan] [--erd] [--jkfactory]
             [--gpu-dfcc] [--dummy-plugin] [--pcmsolver] [--chemps2]
             [--chemps2-dir PATH] [--zlib-dir PATH] [--gsl-dir PATH]
             [--hdf5-dir PATH] [--extra-cc-flags STRING]
             [--extra-cxx-flags STRING] [--extra-fc-flags STRING]
             [--extra-ld-flags STRING] [--custom-cc-flags STRING]
             [--custom-cxx-flags STRING] [--custom-fc-flags STRING]
             [build path]
             ...


---

### How to configure code to use high angular momentum basis sets SKELETON

The LibIn

* ######Build with Higher Angular Momentum

    ```
    setup --max-am-eri 6
    ```

* ###### Relevant ``setup`` Options:

    ```
    --max-am-eri MAX_ANGULAR_MOMENTUM
                                  The maximum angular momentum level (1=p, 2=d, 3=f,
                                  etc.) for the libint and libderiv packages. Note: A
                                  value of N implies a maximum first derivative of N-1,
                                  and maximum second derivative of N-2. [default: 5]
    ```

* ###### Relevant ``cmake`` Options:

    ```
    -DLIBINT_OPT_AM=MAX_ANGULAR_  -Maximum angular momentum level
    ```
---



* #####Relevant ``setup`` Options:

    ```
positional arguments:
  build path            build directory [default: /theoryfs2/ds/cdsgroup/psi4-
                        compile/psi4mangle/psi4/objdir]
    ```


* #####Relevant ``setup`` Options:

    ```
  --type [{release,debug,profile}]
                        set the CMake build type [default: release]
    ```

* #####Relevant ``setup`` Options:

    ```
  --prefix PATH         set the install path for make install [default:
                        /usr/local/psi4]
    ```

* #####Relevant ``setup`` Options:

    ```
    --extra-ld-flags STRING
                          extra linker flags (usually -Llibdir -llibname type
                          arguments) [default: None]
    ```

* #####Relevant ``setup`` Options:

    ```
  -D STRING             forward directly to cmake (example: -D ENABLE_THIS=1
                        -D ENABLE_THAT=1); you can also forward CPP defintions
                        all the way to the program (example: -D CPP="-DDEBUG")
                        (default: [])

    ```


### How to configure code to use high angular momentum basis sets SKELETON

The LibIn

* ######Build with Higher Angular Momentum

    ```
    setup --max-am-eri 6
    ```

* ###### Relevant ``setup`` Options:

    ```
    --max-am-eri MAX_ANGULAR_MOMENTUM
                                  The maximum angular momentum level (1=p, 2=d, 3=f,
                                  etc.) for the libint and libderiv packages. Note: A
                                  value of N implies a maximum first derivative of N-1,
                                  and maximum second derivative of N-2. [default: 5]
    ```

* ###### Relevant ``cmake`` Options:

    ```
    -DLIBINT_OPT_AM=MAX_ANGULAR_  -Maximum angular momentum level
    ```

---

### How to configure code to use high angular momentum basis sets SKELETON

The LibIn

* ######Build with Higher Angular Momentum

    ```
    setup --max-am-eri 6
    ```

* ###### Relevant ``setup`` Options:

    ```
    --max-am-eri MAX_ANGULAR_MOMENTUM
                                  The maximum angular momentum level (1=p, 2=d, 3=f,
                                  etc.) for the libint and libderiv packages. Note: A
                                  value of N implies a maximum first derivative of N-1,
                                  and maximum second derivative of N-2. [default: 5]
    ```

* ###### Relevant ``cmake`` Options:

    ```
    -DLIBINT_OPT_AM=MAX_ANGULAR_  -Maximum angular momentum level
    ```
---
### How to configure code to use high angular momentum basis sets SKELETON

The LibIn

* ######Build with Higher Angular Momentum

    ```
    setup --max-am-eri 6
    ```

* ###### Relevant ``setup`` Options:

    ```
    --max-am-eri MAX_ANGULAR_MOMENTUM
                                  The maximum angular momentum level (1=p, 2=d, 3=f,
                                  etc.) for the libint and libderiv packages. Note: A
                                  value of N implies a maximum first derivative of N-1,
                                  and maximum second derivative of N-2. [default: 5]
    ```

* ###### Relevant ``cmake`` Options:

    ```
    -DLIBINT_OPT_AM=MAX_ANGULAR_  -Maximum angular momentum level
    ```
---
### How to configure code to use high angular momentum basis sets SKELETON

The LibIn

* ######Build with Higher Angular Momentum

    ```
    setup --max-am-eri 6
    ```

* ###### Relevant ``setup`` Options:

    ```
    --max-am-eri MAX_ANGULAR_MOMENTUM
                                  The maximum angular momentum level (1=p, 2=d, 3=f,
                                  etc.) for the libint and libderiv packages. Note: A
                                  value of N implies a maximum first derivative of N-1,
                                  and maximum second derivative of N-2. [default: 5]
    ```

* ###### Relevant ``cmake`` Options:

    ```
    -DLIBINT_OPT_AM=MAX_ANGULAR_  -Maximum angular momentum level
    ```
---
### How to configure code to use high angular momentum basis sets SKELETON

The LibIn

* ######Build with Higher Angular Momentum

    ```
    setup --max-am-eri 6
    ```

* ###### Relevant ``setup`` Options:

    ```
    --max-am-eri MAX_ANGULAR_MOMENTUM
                                  The maximum angular momentum level (1=p, 2=d, 3=f,
                                  etc.) for the libint and libderiv packages. Note: A
                                  value of N implies a maximum first derivative of N-1,
                                  and maximum second derivative of N-2. [default: 5]
    ```

* ###### Relevant ``cmake`` Options:

    ```
    -DLIBINT_OPT_AM=MAX_ANGULAR_  -Maximum angular momentum level
    ```
---
### How to configure code to use high angular momentum basis sets SKELETON

The LibIn

* ######Build with Higher Angular Momentum

    ```
    setup --max-am-eri 6
    ```

* ###### Relevant ``setup`` Options:

    ```
    --max-am-eri MAX_ANGULAR_MOMENTUM
                                  The maximum angular momentum level (1=p, 2=d, 3=f,
                                  etc.) for the libint and libderiv packages. Note: A
                                  value of N implies a maximum first derivative of N-1,
                                  and maximum second derivative of N-2. [default: 5]
    ```

* ###### Relevant ``cmake`` Options:

    ```
    -DLIBINT_OPT_AM=MAX_ANGULAR_  -Maximum angular momentum level
    ```
---
