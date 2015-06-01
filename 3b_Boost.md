Boost libraries
===============

In Psi4, [Boost](www.boost.org) connects the core compiled C++ code with the flexible Python driver.
filesystem python regex serialization system timer chrono thread

<a name="Top">
####Table of Contents

0.

### <a name="examples"></a>Examples
[Return to top](#Top)

 * #####Build Bundled

    ```
    setup
    ```

* #####Link Against Pre-Built

    ```
    setup --boost-incdir=$CONDA/envs/boostenv/include --boost-libdir=$CONDA/envs/boostenv/lib
    ```

---

### <a name="setup"></a>Imposing your will upon CMake
[Return to top](#Top)

* By default, CMake builds the Boost (currently 1.57) that comes bundled with the Psi4 source.

* Supply path to pre-built libraries.



    ```
  --boost-incdir PATH   The includes directory for boost. 'boost/version.hpp'
                        should be in this directory. If this is left blank
                        cmake will attempt to find one on your system. Failing
                        that it will build one for you (default: None)
  --boost-libdir PATH   The libraries directory for boost. If this is left
                        blank cmake will attempt to find one on your system.
                        Failing that it will build one for you (default: None)
    ```
### <a name="setup"></a>Imposing your will upon CMake
[Return to top](#Top)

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


CMake goes looking for libraries in typical directories in your computer. If the needed libraries are installed somewhere else, you should help CMake in finding them by setting _hint variables_.
The hint variables are usually defined in the corresponding `Find*.cmake` module.
For Boost they are:

    BOOST_INCLUDEDIR       - Preferred include directory e.g. <prefix>/include
    BOOST_LIBRARYDIR       - Preferred library directory e.g. <prefix>/lib

These can be set using the `--boost-incdir` and `--boost-libdir` options of the `setup` script.

---

### <a name="recommendations"></a>Recommendations
[Return to top](#Top)

D. Boost Libraries

     PSI4 can use a user-provided boost C++ library, or, alternatively,
     build the boost version 1.53.0 that comes bundled with the distribution.
     By default, PSI4 will look in your include/library paths for
     a compatible and complete boost installation (boost 1.46 or newer). A
     boost installation in a nonstandard location can be specified by the
     ``--with-boost=PATH`` and ``--with-boost-libdir=PATH`` configure flags. If a
     default or user-specified boost installation is found to be incomplete,
     incompatible, or nonexistent, boost 1.53.0 will be unpacked automatically
     and built as part of the PSI4 build process.

     Relevant Configure Options:

     * ``--with-boost[=value]`` --- Use Boost library from a standard location
       if yes (default), from the specified location if <path>, or disable
       it if no.

     * ``--with-boost-libdir=directory`` ---
       Force given directory for boost libraries. Note that this will override
       library path detection, so use this parameter only if default library
       detection fails and you know exactly where your boost libraries are
       located. 
 
     * ``--with-boost-filesystem[=special-lib]`` ---
       Use the Filesystem library from boost. It is possible to specify a 
       certain library for the linker e.g., ::

          --with-boost-filesystem=boost_filesystem-gcc-mt

     * ``--with-boost-python`` --- Specify the boost python library or suffix to use.

     * ``--with-boost-regex[=special-lib]`` ---
       Use the Regex library from boost. It is possible to specify a certain
       library for the linker e.g., ::

          --with-boost-regex=boost_regex-gcc-mt-d-1_33_1

     * ``--with-boost-serialization[=special-lib]`` ---
       Use the Serialization library from boost. It is possible to specify a
       certain library for the linker e.g., ::

          --with-boost-serialization=boost_serialization-gcc-mt-d-1_33_1

     * ``--with-boost-system[=special-lib]`` ---
       Use the System library from boost. It is possible to specify a certain
       library for the linker e.g., ::

          --with-boost-system=boost_system-gcc-mt

     * ``--with-boost-thread[=special-lib]`` ---
       Use the Thread library from boost. It is possible to specify a certain
       library for the linker e.g., ::

          --with-boost-thread=boost_thread-gcc-mt
     
---
