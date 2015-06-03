C++ and C Compilers
===================

In Psi4, a Fortran compiler is only a formality for core features but may be required for add-ons.

### <a name="examples"></a>Examples

 * #####Build with Compilers in $PATH

    ```
    setup
    ```

* #####Build with Specific Compiler

    ```
    setup --python=/path/to/python/interpreter
    ```

* #####Link Against [Conda Psi4dependencies Package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)

    ```
    setup --conda-dependdir=$CONDA/envs/p4dep
    ```

---

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
    --cc STRING           set the C compiler [default: pick automatically or
                          based on CC=...] (default: None)
    --cxx STRING          set the C++ compiler [default: pick automatically or
                          based on CXX=...] (default: None)
    --extra-cc-flags STRING
                        additional C flags [default: None]
    --extra-cxx-flags STRING
                        additional C++ flags [default: None]
    --custom-cc-flags STRING
                        replacement [default: None]
    --custom-cxx-flags STRING
                        replacement [default: None]
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DCMAKE_C_COMPILER=STRING      - C compiler
    -DCMAKE_CXX_COMPILER=STRING    - C++ compiler
    -DEXTRA_C_FLAGS="STRING"       - additional C flags
    -DEXTRA_CXX_FLAGS="STRING"     - additional C++ flags
    -DCUSTOM_C_FLAGS="STRING"      - replacement C flags
    -DCUSTOM_CXX_FLAGS="STRING"    - replacement C++ flags
    ```

---
### <a name="notes"></a>Notes

* Default compilers: ``gcc``/``g++`` (C/C++)

* Approved compilers: ``gcc``/``g++`` (GNU), ``clang`` (Apple), ``icc``/``icpc`` (Intel)

* When the value of ``--extra-cc-flags`` or ``--extra-cxx-flags`` is appended to the default flags, no checks are performed for compatibility with the defaults.

* When the value of ``--custom-cc-flags`` or ``--custom-cxx-flags`` replaces the default flags, no checks are performed for suitability.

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