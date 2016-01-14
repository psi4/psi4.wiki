CheMPS2 Library
===============

In Psi4, [CheMPS2](https://github.com/SebastianWouters/CheMPS2) is a library that provides additional quantum chemical capabilities (DMRG).

### <a name="examples"></a>Examples

* #####Build Bundled

    ```
    setup
    ```

* #####Build _Without_ CheMPS2

    ```
    setup --chemps2 off
    ```


* #####Build Bundled with Specific GSL

    ```
    setup --gsl-dir /path/to/gsl
    ```

* #####Link Against Pre-Built

    ```
    setup --chemps2-dir /path/to/chemps2/root
    ```

* #####Link Against Pre-Built with Specific GSL and HDF5
    ```
    setup --chemps2-dir /path/to/chemps2/root --gsl-dir /path/to/gsl --hdf5-dir /path/to/hdf5/root
    ```

---
<!---
* #####Link Against Pre-Built [Conda Psi4dependencies Package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)

    ```
    setup --conda-dependdir=$CONDA/envs/p4dep
    ```

--->

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
    --chemps2 {on,off}          Enable CheMPS2 external project (requires HDF5, GSL,
                                ZLIB). If this is left blank, CheMPS2 will be
                                included. (default: None)
    --chemps2-dir PATH          The install directory for a pre-built CheMPS2.
                                'lib/chemps2.so' and 'include/chemps2/DMRG.h' should
                                be in this directory. If this is left blank cmake will
                                build one for you. (default: None)
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DENABLE_CHEMPS2=ON         - enable CheMPS2 (OFF to disable)
    -DCHEMPS2_ROOT=PATH         - Preferred CheMPS2 directory
```

* #####Relevant Preprocessor Options:

    ```
    ENABLE_CHEMPS2              - set when CheMPS2 is enabled
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: Optional

---