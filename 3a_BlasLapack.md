Prerequisites: BLAS and LAPACK libraries
========================================

<a name="Top">
####Table of Contents

0.

---

### <a name="quiz"></a>Find-the-code Quiz
[Return to top](#Top)

---


### <a name="recommendations"></a>Recommendations
[Return to top](#Top)

Much of the speed and efficiency of the PSI4 programs depends on the
corresponding speed and efficiency of the available BLAS and LAPACK libraries
(especially the former).  In addition, the most common compilation problems
involve these libraries.  Users may therefore wish to consider the following
BLAS and LAPACK recommendations when building PSI4:

(1) It is NOT wise to use the stock BLAS library provided with many
    Linux distributions like RedHat. This library is usually just the
    netlib distribution and is completely unoptimized. PSI4's
    performance will suffer if you choose this route. 

    The choice of LAPACK is less critical, and so the unoptimized
    netlib distribution is acceptable.  If you do choose to use the
    RedHat/Fedora stock BLAS and LAPACK, make sure that the blas-devel
    and lapack-devel packages are installed.

(2) Perhaps the best choice, if you have it available, is
    Intel's MKL library, which includes BLAS and LAPACK (note: use
    version 11 or later, we had reports of occasional errors using version 
    10).  MKL is efficient and works well in threaded mode.

    Otherwise, the simplest choice is to use ATLAS
    (http://math-atlas.sourceforge.net/), which is readily available
    on all Linux distributions. Another alternative is OpenBLAS
    (https://github.com/xianyi/OpenBLAS, formerly GotoBLAS). These
    work well on nearly every achitecture to which the PSI4 developers
    have access, though we have identified at least one case in which
    the Goto libraries yielded faulty DGEMM calls.  On Mac OS X
    systems, the vecLib package that comes with Xcode works well.

    If you prefer to use the ACML
    (http://developer.amd.com/tools/cpu-development/amd-core-math-library-acml/)
    we highly recommend using the latest version. Older versions
    of ACML have been known to cause problems.

.. _`sec:install_IV_3`:

(3) PSI4 does not require a Fortran compiler, unless the resident BLAS
    and LAPACK libraries require Fortran-based system libraries.  If you see
    compiler complaints about missing symbols like "do_fio" or "e_wsfe", then
    your libraries were most likely compiled with g77 or gfortran, which
    require ``-lg2c`` to resolve the Fortran I/O calls.  Use of the same gcc
    package for PSI4 should normally resolve this problem.

(4) The PSI4 configure script can often identify and use several
    different BLAS and LAPACK libraries, but its ability to do this
    automatically depends on a number of factors, including correspondence
    between the compiler used for PSI4 and the compiler used to build
    BLAS/LAPACK, placement of the libraries in commonly searched directories,
    etc. PSI4's configure script will find your BLAS and LAPACK if any of the
    the following are installed in standard locations (e.g. ``/usr/local/lib``):

    (a) ATLAS: ``libf77blas.a`` and ``libatlas.a``, plus netlib's ``liblapack.a``
    (b) MKL 8: ``libmkl.so`` and ``libmkl_lapack64.a`` (with the corresponding
        Intel compilers)
    (c) Goto: ``libgoto.a`` and netlib's ``liblapack.a``
    (d) Cray SCSL (e.g. on SGI Altix): ``libscs.so`` (NB: No Fortran compiler
        is necessary in this case, so ``--with-fc=no`` should work.)
    (e) ESSL (e.g. on AIX systems): ``libessl.a``


(5) If configure cannot identify your BLAS and LAPACK libraries
    automatically, you can specify them on the command-line using the
    ``--with-blas`` and ``--with-lapack`` arguments described above.  Here are a few
    examples that work on the PSI4 developers' systems:

    (a) Linux with ATLAS::

        --with-blas='-lf77blas -latlas' --with-lapack='-llapack -lcblas'

    (b) Mac OS X with vecLib::

        --with-blas='-altivec -framework vecLib' --with-lapack=' '

    (c) Linux with MKL 8.1 and icc/icpc/ifort 9.1::

        --with-libdirs=-L/usr/local/opt/intel/mkl/8.0.2/lib/32 --with-blas=-lmkl --with-lapack=-lmkl_lapack32

    (d) Linux on ia32 with MKL 10.1 and icc/icpc 11.0::

        --with-blas='-Wl,--start-group -L/usr/local/opt/intel/mkl/10.1.0.015/lib/32 -l mkl -Wl,--end-group -lguide -lpthread'

* Compilation notes for ATLAS

  These shortcut notes might be helpful if you are using Linux.  However,
  we recommend reading and following the full ATLAS installation notes.

  You'll need a Fortran compiler installed.   

  Unpack the source code, then make a compilation directory (could
  be an obj subdirectory in the source directory, or elsewhere).

  Turn off CPU throttling so the auto-tuning capabilities have a chance
  to work.  On Linux, this can be tune using ::

     /usr/bin/cpufreq-selector -g performance

  cd into the compilation directory and run the source
  directory configure script there, with any necessary flags, e.g., ::
    
     /usr/local/src/atlas/configure --prefix=/usr/local/atlas

  where prefix gives the installation directory.
  It should automatically detect if you're on an x86_64

  Then make and check using ::

     make; make check; make ptcheck

  And install ::

     make install
   
* Compilation notes for netlib's LAPACK

  These shortcut notes might be helpful if you are using Linux.  However,
  we recommend reading and following the full LAPACK installation notes.

  You'll need a Fortran compiler installed.

  If you decide to compile LAPACK from source, it may be obtained from 
  http://www.netlib.org/lapack/.  Unpack the source code, and in the
  top-level source directory, you need to create a make.inc file with
  the appropriate options for your machine.  For Linux/gfortran,
  simply ::
 
     cp make.inc.example make.inc

  Next, edit BLASLIB in make.inc to point to your BLAS library
  (full pathnames are recommended)::

     BLASLIB = /home/david/software/atlas3.9.25/lib/libf77blas.a /home/david/software/atlas3.9.25/lib/libatlas.a

  Edit Makefile as necessary (probably not needed). ::

     make

  Copy the resulting file [lapack_($ARCH).a] where you want it
  (a standard location like /usr/local/lib is easier for PSI to find).
  It is probably helpful to rename the file liblapack.a.
     
---

