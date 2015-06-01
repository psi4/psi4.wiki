Python Interpreter and Libraries
================================

In Psi4, [Python](www.python.org) allows the core compiled C++ code to be flexibly accessed for manipulation and extension in an interpreted language.

### <a name="examples"></a>Examples

 * #####Build Bundled

    ```
    setup
    ```

* #####Build Bundled Against Specific Python

    ```
    setup --python=/path/to/python/executable
    ```

* #####Link Against Pre-Built

    ```
    setup --boost-incdir=$CONDA/envs/boostenv/include --boost-libdir=$CONDA/envs/boostenv/lib
    ```

* #####Link Against Pre-Built [Conda Psi4dependencies Package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)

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
    -DPYTHON_INTERPRETER=PYTHON  - path to the Python interpreter
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: Required

* Minimum action to build: None. By default, the Boost source bundled with the Psi4 distribution will be built.

* Allowed versions: ``2.6``, ``2.7``, ``3.3``, ``3.4`` (test with ``python --version``)

* _Python3_: The code has been adapted for compatibility with both Python 2 and 3, but the latter isn't tested much. Python 3 may well be broken at any given time. Let the developers know, and we'll fix it.

* CMake Python detection is shaky on the key point of finding a **matching** Python interpreter and library.

Due to particular problems with this in CMake 2.8, we require CMake 3.0 as minimum version. ~~The `FindPythonInterp.cmake` and `FindPythonLibs.cmake` are much better and it's simply too much (useless) effort to patch up the older versions of these modules.~~
It turns out that even using the latest CMake 3.1.0 release candidate leads to unmatching interpreter/libraries found. I inserted some macros that explicitly force `FindPythonLibs.cmake` to look for libraries and headers in directories suggested by the interpreter.
I would anyway keep CMake 3.0 as minimum required version. It has better documentation online than the preceding versions and I always have the hope that the Python stuff is going to be fixed natively one day.


For Python detection, the `FindPythonLibs.cmake` module is hooked up to detection of the Python interpreter. You can hint which Python interpreter to use by exporting the variable:

    PYTHON_EXECUTABLE          - path to the Python interpreter
    
    ```

this can be set using the `--python` option of the `setup` script.

* Bundled version: ``1.57`` (May 2015)

* Required Compiled Boost Modules:

     * chrono
     * filesystem
     * python
     * regex
     * serialization
     * system
     * timer
     * thread

* Psi4 links against *static* (e.g. ``libboost_filesystem-1_57.a``) not dynamic (i.e., ``.so`` or ``.dylib``) libraries

* Errors can occur at linktime or runtime if the Boost python library is not compiled against the same Python as Psi4 itself. This *cannot* be fixed by ``install_name_tool`` (Mac) or ``patchelf`` (Linux). Ensure Python compatibility by doing [this](#build-bundled-against-specific-python) or [this](#link-against-pre-built-conda-psi4dependencies-package).

---

CMake goes looking for libraries in typical directories in your computer. If the needed libraries are installed somewhere else, you should help CMake in finding them by setting _hint variables_.
The hint variables are usually defined in the corresponding `Find*.cmake` module.
For Boost they are:

    BOOST_INCLUDEDIR       - Preferred include directory e.g. <prefix>/include
    BOOST_LIBRARYDIR       - Preferred library directory e.g. <prefix>/lib

These can be set using the `--boost-incdir` and `--boost-libdir` options of the `setup` script.


[Return to top](#Top)
  * By default, CMake builds the Boost (currently 1.57) that comes bundled with the Psi4 source.

* Supply path to pre-built libraries.

---