# STOP! This page is out-of-date and is superseded by [the docs](http://psicode.org/psi4manual/master/external.html)

Zlib Library
============

In Psi4, [Zlib](http://www.zlib.net/) is a handy data compression/decompression library.

### <a name="examples"></a>Examples

 * #####Rely on Auto-Detection

    ```
    setup
    ```

* #####Link Against Specific Location

    ```
    setup --zlib-dir=/path/to/zlib/rootdir
    ```

* #####Link Against Pre-Built [Conda Psi4dependencies Package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)

    ```
    setup --conda-dependdir=$CONDA/envs/p4dep
    ```

---

### <a name="setup"></a>Imposing your will upon CMake

* #####Relevant ``setup`` Options:

    ```
    --zlib-dir PATH       The root directory for zlib. 'include/zlib.h' and
                          'lib/libz.so' (or similar) should be in this
                          directory. If this is left blank cmake will attempt to
                          find one on your system. (default: None)
    ```

* #####Relevant ``cmake`` Options:

    ```
    -DZLIB_ROOT=PATH      - preferred zlib directory
    ```

---
### <a name="notes"></a>Notes

* Dependency Status: Optional

---