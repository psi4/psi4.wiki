Getting and Using the Binary
----------------------------

Moved to the Sphinx documentation: http://sirius.chem.vt.edu/psi4manual/master/conda.html

Building the Binary
-------------------

These aren't all the tricks to get a generic binary, just tips to get a psi4 package through ``conda build psi4``

* from basic miniconda installation
    
    ```
    >>> conda update conda
    >>> conda install conda-build
    >>> conda install jinja2
    >>> conda install binstar
    ```

* handy ``.condarc`` settings
   * subscribe to psi4 binstar testing channel

       ```
       >>> conda config --add channels http://conda.binstar.org/psi4/channel/testing
       ```

   * subscribe to psi4 binstar channel

       ```
       >>> conda config --add channels https://conda.binstar.org/psi4
       ```

   * auto upload conda-build packages (if you don't want to auto-upload a particular build, invoke with ``conda build --no-binstar-upload psi4``)

       ```
       >>> conda config --set binstar_upload yes
       ```

   * resulting ``~/.condarc`` (2-character indent matters in yaml formatting)

       ```
       >>> cat ~/.condarc
       channels:
         - https://conda.binstar.org/psi4
         - http://conda.binstar.org/psi4/channel/testing
         - defaults
       binstar_upload: yes
       ```

* set build directory. ``export CONDA_BLD_PATH=/scratch/cdsgroup/conda-builds`` to build elsewhere than the default ``Miniconda/conda-bld/work/build``.
   
* relocatable binary. Fixed by conda-build 1.13.0. As of conda-build 1.11.0, patchelf is setting ``RUNPATH`` to ``$ORIGIN/../lib``. This is being changed (https://github.com/conda/conda-build/pull/345) to set ``RPATH``. Once in place, psi4 will properly find conda libpython (so long as it's been created in an environment with python) over any system python in ``LD_LIBRARY_PATH``. Until then, edit ``/pathto/miniconda/pkgs/conda-build-1.11.0-py27_0/lib/python2.7/site-packages/conda_build/post.py`` so that the patchelf line has ``--force-rpath`` like ``call([patchelf, '--force-rpath', '--set-rpath', rpath, path])``. The proof is in the installed executable. Below (``RPATH``) is right. If it says ``RUNPATH``, it's susceptible to influence from ``LD_LIBRARY_PATH``.

   ```
   >>> readelf -d /pathto/miniconda/envs/p4envR/bin/psi4
   Dynamic section at offset 0x43b9c68 contains 34 entries: 
     Tag        Type                         Name/Value
   . . .
   0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
   0x000000000000000f (RPATH)              Library rpath: [$ORIGIN/../lib]
   ```

Getting and Using the ``Psi4dependencies`` Package
--------------------------------------------------

* Contents:

* Install into a conda environment. Installing into the primary conda tree is fine for users of the binary, but if you're going to be compiling Psi4, it's important to be able to separate system and conda libraries and headers.

* Do something like the following. You must be subscribed to the psi4 binstar channel.

    ```
    >>> conda create -n p4dep psi4dependencies
    >>> ls $CONDA/envs/p4dep/lib
    ```

* $CONDA/envs/p4dep is now ready to be used as an argument to ``setup``
   
    

