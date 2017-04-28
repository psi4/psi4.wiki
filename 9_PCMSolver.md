# STOP! This page is out-of-date and is superseded by [the docs](http://psicode.org/psi4manual/master/external.html)

PCMSolver Library
=================

In Psi4, [PCMSolver](https://github.com/PCMSolver/pcmsolver) is a library that provides additional quantum chemical capabilities (solvation modeling).

### <a name="examples"></a>Examples

* #####Build Bundled with Intel Fortran Compiler

    ```
    setup --pcmsolver on --fc ifort
    ```

* #####Build _Without_ PCMSolver

    ```
    setup --pcmsolver off
    ```

* #####Build Bundled with GNU Fortran Compiler and Specific zlib

    ```
    setup --pcmsolver on --fc gfortran --zlib-dir /path/to/zlib/root
    ```

---

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
    --pcmsolver {on,off}        Enable PCMSolver external project (requires Fortran,
                                ZLIB). If this is left blank, PCMSolver will be
                                included if Fortran compiler specified, otherwise not.
                                (default: None)
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DENABLE_PCMSOLVER=ON       - enable PCMSolver library (OFF to disable)
    ```

* #####Relevant Preprocessor Options:

    ```
    HAVE_PCMSOLVER              - set when PCMSolver is enabled
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: Optional

* A Fortran compiler must be specified to enable PCMSolver.

---