PCMSolver Library
=================

In Psi4, [PCMSolver](https://github.com/PCMSolver/pcmsolver) is a library that provides additional quantum chemical capabilities (solvation modeling).

### <a name="examples"></a>Examples

* #####Build PCMSolver with Intel Fortran Compiler

    ```
    setup --pcmsolver on --fc ifort
    ```

* #####Build PCMSolver with GNU Fortran Compiler and Specific zlib

    ```
    setup --pcmsolver on --fc gfortran --zlib-dir /path/to/zlib/root
    ```

---

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
    --pcmsolver {on,off}        Enable PCMSolver [default: off]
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