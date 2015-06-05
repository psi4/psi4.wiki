C++ and C Compilers
===================

In Psi4, a C++ compiler is vital for building the code.

### <a name="examples"></a>Examples

 * #####Build with Auto-detected Compilers in $PATH

    ```
    setup
    ```

* #####Build with Specific (Intel) Compilers in $PATH

    ```
    setup --cc icc --cxx icpc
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
### <a name="notes"></a>Notes and FAQ

* Default compilers: ``gcc``/``g++`` (C/C++)

* Approved compilers: ``gcc``/``g++`` (GNU), ``clang`` (Apple), ``icc``/``icpc`` (Intel)

* When the value of ``--extra-cc-flags`` or ``--extra-cxx-flags`` is appended to the default flags, no checks are performed for compatibility with the defaults.

* When the value of ``--custom-cc-flags`` or ``--custom-cxx-flags`` replaces the default flags, no checks are performed for suitability.

* Dependency Status: Required

* Minimum action to build: None. By default, the Boost source bundled with the Psi4 distribution will be built.

 * For Mac, the necessary ``clang`` compilers can be obtained by installing [XCode](https://itunes.apple.com/us/app/xcode/id497799835). OS X Mavericks and Yosemite are approved; XCode on older versions can't handle some of the advanced C++ language features. Note that this is a _software_ not _hardware_ limitation. As of June 2015, Psi4 can be compiled on a ca. 2009 Mac with approved OS.

* Packages to install for specific OS or package managers:

  * Ubuntu ``g++``

* #####<a name="macxcode"></a> How to obtain C and C++ compilers for Mac without Fink, MacPorts, or Homebrew

  The easiest compiler to get is ``clang`` which is a drop-in replacement for ``gcc`` and ``g++``. Just install XCode.


---