<!--
0. [How to get and use the conda ``Psi4dependencies`` package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)
0. [How to obtain a Fortran compiler for Mac without Fink, MacPorts, or Homebrew](9_Fortran#macgfortran)
0. [How to obtain C and C++ compilers for Mac without Fink, MacPorts, or Homebrew](9_CXX#macxcode)
0. [How to save configuration settings for a future compilation](2_Planning#doconfigure)
0. [How to see the actual compiling commands (or errors) with ``cmake``](0_FAQ#cmakeverbose)
0. [How to get ``vi`` to highlight git's merge conflict syntax](0_FAQ#vigitmerge)
0. [How to see what ``setup`` and ``cmake`` commands are active for the object directory](0_FAQ#setupobjdir)
0. [How to change the scratch location for compiling LibInt and LibDeriv](0_FAQ#libintscratch)
0. [How to get ``cmake`` on a Mac](0_FAQ#getcmakemac)
0. [How to configure code to use high angular momentum basis sets](2_Planning#setupmaxameri)
0. [How to set CMake and Preprocessor options through the ``setup`` script](2_Planning#setupd)
0. [How to compile for debugging](2_Planning#setuptype)
0. [How to fix error ``RuntimeError: value for ERI``](2_Planning#erroreriam)
-->

<a name="buildquick"></a>
Quick Summary
-------------

This section outlines the main steps of configuring, compiling, and
installing PSI. More detail is given [here](3_Building#builddetailed).

    >>> cd $top-level-psi4-dir
    >>> ./setup --help
    >>> ./setup [your compilation configuration options] objdir
    >>> cd objdir
    >>> make -j`getconf _NPROCESSORS_ONLN`
    >>> make install

---
<a name="builddetailed"></a>
Detailed Instructions
---------------------

0. ##### Plan Directories

   Get ahold of the Psi4 codebase, and navigate to the top level source directory, ``$top-level-psi4-dir``.
    * [How to obtain Psi4: start with find-the-code quiz, end in ``$top-level-psi4-dir``](1_Obtaining#obtainpsi4)

    ```
    >>> cd $top-level-psi4-dir
    ```

   Choose a compilation directory, hereafter ``$objdir``
    * [How to compile elsewhere than ``$top-level-psi4-dir/objdir``](2_Planning#setupobjdir)
    * [How to choose the compilation directory, ``$objdir``](2_Planning#chooseobjdir)

   Choose an installation directory, hereafter ``$prefix``
    * [How to install elsewhere than ``/usr/local/psi4``](2_Planning#setupprefix)

0. ##### Plan Configuration

   Examine the strict and optional software requirements to make sure the target computer has all the necessary dependencies installed.
    * [What are the tools and dependencies strictly required for building Psi4](2_Planning#coredepend)
    * [What are the add-on capabilities for Psi4 and what are their dependencies](2_Planning#addondepend)

   Prepare any necessary or desired configuration options for ``setup``, hereafter ``[your compilation configuration options]``
    * [How to see what build configuration options are available](2_Planning#setuphelp)
    * [How to use ``setup`` to configure Psi4 and invoke CMake](2_Planning#cmakeviasetup)

0. ##### Configure

   Run the configuration script with planned options and directories, as below. It, in turn, invokes CMake which reports on software found or unfound as it scans the computer, then (upon success) creates ``$objdir`` ready for compilation.

    ```
    >>> ./setup [your compilation configuration options] --prefix $prefix $objdir
    ```

0. ##### Compile

   Compile the code (optional `-j` triggers parallel compilation).

    ```
    >>> cd $objdir
    >>> make -j`getconf _NPROCESSORS_ONLN`
    ```

0. ##### Test

    ```
    >>> ctest -R
    ```

0. ##### Install

   If tests pass, install the code.
    * [How to run installed Psi4](2_Planning#runfromprefix)
    * [How to run Psi4 from the compilation directory](2_Planning#runfromobjdir)

    ```
    >>> make install
    ```



B. Configuration and Compilation

   Make an object directory in which you can compile the code ::

      >>> mkdir obj

   Next you need to configure the code. Find a configuration
   :ref:`option line <sec:install_III_1_configurelines>` or combination of
   configuration options at :ref:`Section III(1)A <sec:install_III_1_A>`.

   * Either, use the line directly::

        >>> cd obj
        >>> ../setup [your compilation configuration options here]


   Compile the code, run the tests, and (if tests pass) install it. ::

      >>> make -j`getconf _NPROCESSORS_ONLN`
      >>> ctest -j`getconf _NPROCESSORS_ONLN`
      >>> make install

That's it!  The details about final user configuration are given below in 
:ref:`Section III(7) <sec:install_III_7>`.  If something goes wrong, 
check :ref:`Section VI <sec:install_VI>` about common compilation problems.



* Step 1: Configuration

  A. General Information about Configuration


     In $objdir, run the ``setup`` script found in the $top-level-psi4-dir source
     directory. This script will scan your system to locate certain libraries,
     header files, etc. needed for complete compilation. The script accepts a
     number of options, all of which are listed with ``setup --help``.  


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

     * Intel compiler with MKL math library [highly recommended; if you don't use
       this, then at least make sure you have a threaded BLAS (see BLAS
       recommendations at :ref:`Section IV <sec:install_IV>` below)] ::
     * Gnu compiler with ACML math library (better than MKL for AMD processors) ::
     * g++, optimized ::
     * g++, for debugging ::
     * Compiling for Mac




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

---
### <a name="recompile"></a> How to update and rebuild Psi4

