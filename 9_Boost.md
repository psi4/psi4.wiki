Boost libraries
===============

In Psi4, [Boost](www.boost.org) connects the core compiled C++ code with the flexible Python driver and provides advanced C++ language features.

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
  --boost-incdir PATH   The includes directory for boost. 'boost/version.hpp'
                        should be in this directory. If this is left blank
                        cmake will attempt to find one on your system. Failing
                        that it will build one for you (default: None)
  --boost-libdir PATH   The libraries directory for boost. If this is left
                        blank cmake will attempt to find one on your system.
                        Failing that it will build one for you (default: None)
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DBOOST_INCLUDEDIR=PATH     - Preferred include directory e.g. <prefix>/include
    -DBOOST_LIBRARYDIR=PATH     - Preferred library directory e.g. <prefix>/lib
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: Required

* Minimum action to build: None. By default, the Boost source bundled with the Psi4 distribution will be built.

* Minimum allowed version: ``1.55`` (May 2015)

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

* How to get Boost libraries on a Mac with homebrew

  * Install package ``boost-python`` not ``boost``.

---