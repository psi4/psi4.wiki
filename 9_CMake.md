# STOP! This page is out-of-date and is superseded by [the docs](http://psicode.org/psi4manual/master/external.html)

CMake and CTest Executables
===========================

In Psi4, [CMake](www.cmake.org) controls the compilation process, including dependencies, documentation, tests, and internal and external add-ons, while [CTest](http://www.cmake.org/Wiki/CMake/Testing_With_CTest) provides testing infrastructure.  In order to build Psi4 using CMake, [version 3.0 or higher](http://www.cmake.org/download/) must be used.

### <a name="examples"></a>Examples

 * #####Build with CMake in $PATH

    ```
    setup
    ```

* #####Build with Specific CMake

    ```
    setup --cmake /name/of/or/path/to/cmake/executable
    ```

* #####Build with CMake from [Conda Psi4dependencies Package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)

    ```
    setup --conda-dependdir=$CONDA/envs/p4dep
    ```

---

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
  --show                show CMake command and exit [default: False]
  --cmake STRING        set the CMake executable to use [default: cmake; e.g.
                        --cmake cmake28] (default: cmake)
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: CMake Required, CTest Optional

* Minimum allowed version: ``3.0``

---