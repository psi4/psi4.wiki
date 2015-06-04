

The new Python frontend to CMake is the `setup` script located in the root directory of Psi4:
    Configure Psi4 using CMake



The major difference with the previous `configure.cmake` script is that it accepts `-D` options and forwards them to CMake call directly. The script uses `argparse.py`, I put a copy of it in the `cmake` directory.


mkdir build
cd build
../configure.cmake 
make
make install


  >>> cd $top-level-psi4-dir

II. Brief Summary of Configuration, Compilation, and Installation
-----------------------------------------------------------------

This section outlines the main steps of configuring, compiling, and
installing PSI.  More detail is given below in :ref:`Section III <sec:install_III>`.

B. Configuration and Compilation

   Make an object directory in which you can compile the code ::

      >>> mkdir obj

   Next you need to configure the code. Find a configuration
   :ref:`option line <sec:install_III_1_configurelines>` or combination of
   configuration options at :ref:`Section III(1)A <sec:install_III_1_A>`.

   * Either, use the line directly::

        >>> cd obj
        >>> ../setup [your compilation configuration options here]

   * or, save your configuration options for a future compilation.
     In the top-level psi4 directory, create a file like "do-configure" with 
     the configure command and options on one line. ::

        >>> vi do-configure
        ../setup [your compilation configuration options here]
        >>> chmod u+x do-configure
        >>> cd obj
        >>> ../do-configure

   Compile the code, run the tests, and (if tests pass) install it. ::

      >>> make -j`getconf _NPROCESSORS_ONLN`
      >>> ctest -j`getconf _NPROCESSORS_ONLN`
      >>> make install

That's it!  The details about final user configuration are given below in 
:ref:`Section III(7) <sec:install_III_7>`.  If something goes wrong, 
check :ref:`Section VI <sec:install_VI>` about common compilation problems.


.. _`sec:install_III`:

III. Detailed Installation Instructions
---------------------------------------

This section provides a more detailed explanation of the procedure for
compiling and installing the PSI4 package.


How to choose ``$top-level-objdir``, the compilation directory

* ``$top-level-psi4-dir/objdir`` is a good choice
* in-source builds (``*.cc`` and ``*.o`` in same directory) are disallowed
* builds _outside_ $top-level-psi4-dir are permitted

* Step 1: Configuration

  A. General Information about Configuration

     Choose the compilation directory will be referred to as $objdir for the
        remainder of these instructions.

     In $objdir, run the ``setup`` script found in the $top-level-psi4-dir source
     directory. This script will scan your system to locate certain libraries,
     header files, etc. needed for complete compilation. The script accepts a
     number of options, all of which are listed with ``setup --help``.  The most important of
     these is the ``--prefix`` option, which selects the installation directory for
     the executables, the driver, basis set data, and other
     administrative files. The default ``--prefix`` is ``/usr/local/psi``.

     .. note:: The configure script's ``--prefix`` directory will be referred to as
        $prefix for the remainder of these instructions.

     .. _`sec:install_III_1_A`:

     Besides ``--prefix``, PSI often needs a few additional options for the
     configure script.  To make it easy to recompile later (especially if
     you're a developer), it can be convenient (but not necessary) to to put
     the configure options in a small executable file, so you can re-do the
     configuration later very easily. Let us assume that we will be putting
     the configure options in a file named do-configure, in the top-level
     psi4 directory (we'll keep it up there instead of down in the compilation
     directory $objdir, so that if we delete the compilation directory later,
     we'll still have the do-configure file). All configure options must be
     on one line in the do-configure script.
     
     .. note:: The configure options below are for the most common architectures and
        compilers. The developers would appreciate it if you would share any special
        configuration options that might be needed for less commonly encountered
        situations. 
     
     For g++, if you have BLAS and LAPACK in standard locations (like ``/usr/lib64``),
     configuration is very easy. Pick one of the following scenarios, and place the
     text given in the psi4/do-configure file (all on one long line). Replace the
     text after prefix with whatever directory you want to use for your
     installation directory.

     .. _`sec:install_III_1_configurelines`:

     * Intel compiler with MKL math library [highly recommended; if you don't use
       this, then at least make sure you have a threaded BLAS (see BLAS
       recommendations at :ref:`Section IV <sec:install_IV>` below)] ::


     * Gnu compiler with ACML math library (better than MKL for AMD processors) ::

     * g++, optimized ::
      
     * g++, for debugging ::


     * Compiling for Mac

* How to obtain C and C++ compilers for Mac without Fink, MacPorts, or Homebrew

  The easiest compiler to get is ``clang`` which is a drop-in replacement for ``gcc`` and ``g++``. Just install XCode.

* How to obtain a Fortran compiler for Mac without Fink, MacPorts, or Homebrew

       * Xcode does not provide a Fortran compiler. Although a Fortran compiler is not required for Psi4, a broken one can prevent correct configuration. Do not download the latest version of GFortran from the HPC website; this is unlikely to be compatible with your version of GCC. Instead, you should run ``gcc -v`` to find out what version of GCC you're using, and then download the corresponding GFortran from <http://r.research.att.com/tools/>.  If you configure Psi on a Mac without any Fortran compiler it will set itself up correctly, so this is only necessary if you want a Fortran compiler for other purposes. 



You can configure Psi by adding something like ::

          ../configure --with-plugins

       to the do-configure script. If you want to use the new LLVM compilers that
       ship with Xcode 4 (they compile quicker than GCC), use ::
       
          ../configure --with-plugins --with-cxx=llvm-g++

       .. warning:: If you still happen to encounter an error like::

             checking Fortran symbols... giving up
             configure: error: could not determine fortran symbol names

          adding the following tag to your configure may help ::

             --with-f77symbol=lcu

       .. warning:: An error like the one below has been seen
          when inadvertantly linking to 32-bit libraries ::

             Undefined symbols:
             "_omp_get_num_threads", referenced from:
                 __ZN3psi5dfmp26UDFMP28form_AiaEv.omp_fn.4 in libPSI_dfmp2.a(mp2.o)
                 ...