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

* Bundled version: ``1.57`` (May 2015)

* #####<a name="prebuiltboost"></a>What are the requirements for pre-built Boost libraries

  * Minimum allowed version: ``1.55`` (May 2015)

  * Psi4 links against *static* (e.g. ``libboost_filesystem-1_57.a``) not dynamic (i.e., ``.so`` or ``.dylib``) libraries

  * Required Compiled Boost Modules:

     * chrono
     * filesystem
     * python
     * regex
     * serialization
     * system
     * timer
     * thread

* Errors can occur at linktime or runtime if the Boost python library is not compiled against the same Python as Psi4 itself. This *cannot* be fixed by ``install_name_tool`` (Mac) or ``patchelf`` (Linux). Ensure Python compatibility by doing [this](#build-bundled-against-specific-python) or [this](#link-against-pre-built-conda-psi4dependencies-package).

* Packages to install for specific OS or package managers:

  * Mac Homebrew ``boost-python`` _not_ ``boost``
  * Fedora Linux: ``boost``, ``boost-devel``, ``boost-static``
     * For python3: ``boost-python3`` and ``boost-python3-devel``

---