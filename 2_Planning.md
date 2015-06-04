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
