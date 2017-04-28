# STOP! This page is out-of-date and is superseded by [the docs](http://psicode.org/psi4manual/master/external.html)

HDF5 Library
============

In Psi4, [HDF5](www.hdfgroup.org/HDF5/) is a data and file management library for CheMPS2.

### <a name="examples"></a>Examples

 * #####Rely on Auto-Detection

    ```
    setup
    ```

* #####Link Against Specific Location

    ```
    setup --hdf5-dir /path/to/hdf5/rootdir
    ```

* #####Link Against Pre-Built [Conda Psi4dependencies Package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)

    ```
    setup --conda-dependdir $CONDA/envs/p4dep
    ```

---

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
    --hdf5-dir PATH       The root directory for hdf5. 'include/hdf5.h' and
                          'lib/libhdf5.so' (or similar) should be in this
                          directory. If this is left blank cmake will attempt to
                          find one on your system. (default: None)
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DHDF5_ROOT=PATH      - preferred hdf5 directory
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: Optional

---