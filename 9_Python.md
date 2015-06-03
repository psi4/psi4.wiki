Python Interpreter and Libraries
================================

In Psi4, [Python](www.python.org) allows the core compiled C++ code to be flexibly accessed for manipulation and extension in an interpreted language.

### <a name="examples"></a>Examples

 * #####Rely on Auto-Detection

    ```
    setup
    ```

* #####Link Against Specific Python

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
  --python = PYTHON     The Python interpreter (development version) to use.
                        CMake will detect one automatically, if omitted.
                        (default: None)
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DPYTHON_INTERPRETER=PYTHON     - path to the Python interpreter
    ```

---
### <a name="notes"></a>Notes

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