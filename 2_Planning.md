I. Compilation Prerequisites
----------------------------

* C++ Compiler

* F77 Compiler (the F95 compiler ``gfortran`` with gcc-4.X will work)

  .. note:: The F77 compiler is only used to determine the symbol-naming
     convention of and some system routines for the BLAS and LAPACK libraries
     on a few architectures.  It is optional in a few cases (e.g. Mac OS X
     systems).

* Optimized [BLAS and LAPACK libraries](3a_BlasLapack) (preferably NOT one supplied by a standard
  Linux distribution)

* POSIX threads (Pthreads) library (optional)

* [Python interpreter and corresponding developer libraries](3c_Python) (2.6 or higher; Psi4 is Python3 compatible)

* GNU utilities: (see http://www.gnu.org)

  * make
  * fileutils (esp. install)

* For documentation: (available pre-built off http://www.psicode.org)

  * latex
  * sphinx (version 1.1 or higher)
  * dvipng (for latex math in html)

For Ubuntu users, you will need the following packages installed:
gfortran [for linking to BLAS/LAPACK], g++, autoconf, python-dev 
