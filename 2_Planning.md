Tools and Dependencies for Building Psi4 Core
---------------------------------------------

* [C++ Compiler](3f_CXX)

* [F77 Compiler](3e_Fortran) (the F95 compiler ``gfortran`` with gcc-4.X will work)

  * only used to determine the symbol-naming convention for BLAS and LAPACK libraries
  * optional for Mac OS X

* Optimized [BLAS and LAPACK libraries](3a_BlasLapack) (preferably NOT one supplied by a standard
  Linux distribution)

* Selected [Boost libraries](3b_Boost) (1.55 or higher; optional in that bundled with Psi4 distribution)

* [Python interpreter and corresponding developer libraries](3c_Python) (2.6 or higher; Psi4 is Python3 compatible)

* [CMake](3d_CMake) (3.0 or higher)

* System utilities

  * GNU make
  * GNU install
  * POSIX threads (Pthreads) library

---

Available Add-Ons and their Dependencies
----------------------------------------

* Psi4 Documentation (available pre-built at http://www.psicode.org/psi4manual/master/index.html)

  * ``latex``
  * ``sphinx-build`` (1.1 or higher)
  * ``dvipng`` (for LaTeX math in html)

* [ERD](3g_ERD) (in place of LibInt) [_docs_](http://psicode.org/psi4manual/master/erd.html)

  * [Fortran Compiler](3e_Fortran)

* [PCMSolver](3h_PCMSolver) [_docs_](http://psicode.org/psi4manual/master/pcmsolver.html)

  * [Fortran Compiler](3e_Fortran)
  * [Zlib Library](3i_ZLib)

* [CheMPS2](3j_CheMPS2) [_docs_](http://psicode.org/psi4manual/master/chemps2.html)

  * [GSL Library](3l_GSL)
  * [HDF5](3k_HDF5)

---



For Ubuntu users, you will need the following packages installed:
gfortran [for linking to BLAS/LAPACK], g++, autoconf, python-dev 
