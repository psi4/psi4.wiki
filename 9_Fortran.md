# STOP! This page is out-of-date and is superseded by [the docs](http://psicode.org/psi4manual/master/external.html)

Fortran Compiler
================

In Psi4, a Fortran compiler is only a formality for core features but may be required for add-ons.

### <a name="examples"></a>Examples

 * #####Build with Auto-detected ``gfortran`` Compiler in $PATH

    ```
    setup
    ```

* #####Build with Specific (Intel) Compiler

    ```
    setup --fc ifort
    ```

---

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
  --fc STRING           set the Fortran compiler [default: pick automatically
                        or based on FC=...] (default: None)
  --extra-fc-flags STRING
                        additional Fortran flags [default: None]
  --custom-fc-flags STRING
                        replacement Fortran flags [default: None]
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DCMAKE_Fortran_COMPILER=STRING    - Fortran compiler
    -DEXTRA_Fortran_FLAGS="STRING"     - additional Fortran flags
    -DCUSTOM_Fortran_FLAGS="STRING"    - replacement Fortran flags
    ```

* #####Relevant Preprocessor Options:

    ```
    HAVE_FORTRAN                       - set when Fortran enabled
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: Required (except for Mac OS X)

* #####<a name="approvedfc"></a> What Fortran compilers are approved

  On Linux and Mac, ``gfortran`` (GNU, with gcc-4.X) and  ``ifort`` (Intel) work nicely.

* #####<a name="fortranflags"></a> How to set Fortran compiler flags for the whole project and plugins

  0. specifying the build type via `setup --type=[{release,debug,profile}]` sets some sensible defaults from [``FortranFlags.cmake``](../blob/master/cmake/compilers/FortranFlags.cmake) for the three cases.
  0. _OR_ by specifying the build type and some ``--extra-fc-flags`` to be appended to the default flags. No checks are performed for compatibility with the defaults.
  0. _OR_ by specifying ``--custom-fc-flags`` to replace the default flags. No checks are performed for suitability.

* Packages to install for specific OS or package managers:

  * Ubuntu ``gfortran``

* #####<a name="macgfortran"></a> How to obtain a Fortran compiler for Mac without Fink, MacPorts, or Homebrew

  Xcode does not provide a Fortran compiler. Although a Fortran compiler is not required for Psi4, a broken one can prevent correct configuration. Do not download the latest version of GFortran from the HPC website; this is unlikely to be compatible with your version of GCC. Instead, you should run ``gcc -v`` to find out what version of GCC you're using, and then download the corresponding GFortran from <http://r.research.att.com/tools/>.  If you configure Psi on a Mac without any Fortran compiler it will set itself up correctly, so this is only necessary if you want a Fortran compiler for other purposes. 

---