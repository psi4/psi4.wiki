Fortran Compiler
================

In Psi4, a Fortran compiler is only a formality for core features but may be required for add-ons.

### <a name="examples"></a>Examples

 * #####Build with Compiler in $PATH

    ```
    setup
    ```

* #####Build with Specific Compiler

    ```
    setup --python /path/to/python/interpreter
    ```

* #####Link Against [Conda Psi4dependencies Package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)

    ```
    setup --conda-dependdir=$CONDA/envs/p4dep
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

* Approved compilers: ``gfortran`` (GNU), ``ifort`` (Intel)

* (the F95 compiler ``gfortran`` with gcc-4.X will work)

* When the value of ``--extra-fc-flags`` is appended to the default flags, no checks are performed for compatibility with the defaults.

* When the value of ``--custom-fc-flags`` replaces the default flags, no checks are performed for suitability.

* Dependency Status: Required

* Minimum action to build: None. By default, the Boost source bundled with the Psi4 distribution will be built.

* Allowed versions: ``2.6``, ``2.7``, ``3.3``, ``3.4`` (test with ``python --version``)

* _Python3_: The code has been adapted for compatibility with both Python 2 and 3, but the latter isn't tested much. Python 3 may well be broken at any given time. Let the developers know, and we'll fix it.

* CMake Python detection is shaky on the key point of finding a **matching** Python interpreter and library. Due to particular problems with this in CMake 2.8, we require CMake 3.0 as minimum version. Even the latest CMake 3.1.0 release candidate can lead to unmatching interpreter/libraries found. So the `FindPythonLibs.cmake` module in Psi4 includes some macros that explicitly force searches for libraries and headers in directories suggested by the interpreter.

* Psi4 links against *static* (e.g. ``libboost_filesystem-1_57.a``) not dynamic (i.e., ``.so`` or ``.dylib``) libraries

* Errors can occur at runtime if the active python interpreter in your shell does not correspond with the python library Psi4 is compiled against. Compare the interpreter (``which python``) and the runtime library (``ldd psi4``), and adjust your shell if they don't look to match.

* In addition to the Python interpreter (e.g., ``python``), Psi4 requires the Python developer libraries (e.g., ``libpython.so``). ``cmake`` will fail if these aren't present, or look for the ``python-config`` corresponding to your interpreter (e.g., ``python2.6-config`` if your interpreter is ``python2.6``). If not found, you may need to install additional OS packages:

  * Fedora ``python-devel``
  * Ubuntu ``python-dev``

---