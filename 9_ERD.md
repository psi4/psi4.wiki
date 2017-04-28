# STOP! This page is out-of-date and is superseded by [the docs](http://psicode.org/psi4manual/master/external.html)

ERD Library
===========

In Psi4, [ERD](http://onlinelibrary.wiley.com/doi/10.1002/jcc.21018/abstract) is an integral package that be used in place of LibInt.

### <a name="examples"></a>Examples

 * #####Build with LibInt Integrals

    ```
    setup
    ```

* #####Build with ERD Integrals and Intel Fortran Compiler

    ```
    setup --erd on --fc ifort
    ```

---

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
    --erd                 Add support for the ERD integral package [default:
                          False]
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DENABLE_LIBERD=ON    - enable ERD integral package (OFF to disable)
    ```

* #####Relevant Preprocessor Options:

    ```
    HAVE_ERD              - set when ERD is enabled
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: Optional

* ATTN Bullet point here about whether ERD is a full replacement for LibInt or if it's missing some functionality.

* A Fortran compiler must be specified to enable ERD

---