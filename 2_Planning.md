I. Compilation Prerequisites
----------------------------

* C++ Compiler

* F77 Compiler (the F95 compiler ``gfortran`` with gcc-4.X will work)

  .. note:: The F77 compiler is only used to determine the symbol-naming
     convention of and some system routines for the BLAS and LAPACK libraries
     on a few architectures.  It is optional in a few cases (e.g. Mac OS X
     systems).

* Optimized BLAS library (preferably NOT one supplied by a standard
  Linux distribution; see recommendations at :ref:`Section IV <sec:install_IV>` below)

* Optimized LAPACK library (preferably NOT one supplied by a standard
  Linux distribution; see recommendations at :ref:`Section IV <sec:install_IV>` below)

* POSIX threads (Pthreads) library (optional)

* Python interpreter (2.6 or higher; psi4 is Python3 compatible)

* Python developer libraries corresponding to your interpreter.

  .. note:: To check to see if you have the Python developer libraries
     installed look for the Python config program. If your Python interpreter
     is named ``python`` look for the config program ``python-config``,
     likewise if your interpreter is ``python2.6``, the config program is
     ``python2.6-config``. If you cannot find the config program the
     developer libraries will not be detected and the PSI4 configure script
     will fail. The library is called ``python-devel`` for Fedora and
     ``python-dev`` for Ubuntu.

* GNU utilities: (see http://www.gnu.org)

  * make
  * autoconf (version 2.52 or higher)

    .. note:: autoconf is only needed for special
       architectures or to compile the development branch.

  * aclocal
  * fileutils (esp. install)

* For documentation: (available pre-built off http://www.psicode.org)

  * latex
  * sphinx (version 1.1 or higher)
  * dvipng (for latex math in html)

For Ubuntu users, you will need the following packages installed:
gfortran [for linking to BLAS/LAPACK], g++, autoconf, python-dev 
