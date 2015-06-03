ZLib Library
============

In Psi4, [Zlib](http://www.zlib.net/) is a handy data compression/decompression library.

### <a name="examples"></a>Examples

 * #####Rely on Auto-Detection

    ```
    setup
    ```

* #####Link Against Specific Location

    ```
    setup --zlib-dir=/path/to/zlib/rootdir NYI
    ```

* #####Link Against Pre-Built [Conda Psi4dependencies Package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)

    ```
    setup --conda-dependdir=$CONDA/envs/p4dep
    ```

---

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
    --zlib-dir PATH        The root directory for zlib. ``include/zlib.h`` and 
                           ``lib/libz.so should be in this directory. If this is left blank
                           cmake will attempt to find one on your system. (default: None)
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DZLIB_ROOT="PATH"    - enable ERD integral package (OFF to disable)
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: Optional

---