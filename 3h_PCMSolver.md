PCMSolver Library
=================

In Psi4, [PCMSolver](https://github.com/PCMSolver/pcmsolver) is a library that provides additional quantum chemical capabilities (solvation modeling).

### <a name="examples"></a>Examples

* #####Build PCMSolver with Auto-detected Fortran Compiler

    ```
    setup --pcmsolver
    ```

* #####Build PCMSolver with Specific (Intel) Fortran Compiler

    ```
    setup --erd --fc ifort
    ```

---

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
    --pcmsolver                 Enable PCMSolver [default: False]
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DENABLE_PCMSOLVER=ON       - enable PCMSolver library (OFF to disable)
    ```

* #####Relevant Preprocessor Options:

    ```
    HAVE_PCMSOLVER              - set when ERD is enabled
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: Optional

---