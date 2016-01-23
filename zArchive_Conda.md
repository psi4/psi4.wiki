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

Getting and Using the ``psi4metapackage`` Package
-------------------------------------------------

Separate from the pre-compiled Psi4 binary that is served up on `anaconda.org`, conda can be useful in providing dependencies and add-ons for a conventional from-source Psi4 build. These handy packages are collected into a metapackage, https://anaconda.org/psi4/psi4metapackage .

* Contents are libraries that are useful to save time compiling the code:
  * python 2.7
  * boost 1.57
  * chemps2 1.5
  * pcmsolver
  * hdf5
  * gsl
  * zlib

* If you don't have a miniconda or anaconda installation yet, follow instructions http://psicode.org/psi4manual/master/conda.html#quick-installation up through subscribing to the psi4 channel

* Install metapackage into a conda environment. Installing into the primary conda tree is fine for users of the binary, but if you're going to be compiling Psi4, it's important to be able to separate system and conda libraries and headers.
  ```bash
  >>> conda create -n p4meta psi4metapackage
  ```
  The result should be something like the below, particularly in which packages are coming from the psi4 channel. Check that boost is exactly `1.57.0-0` as not all boosts are created equal.
  ```bash
The following NEW packages will be INSTALLED:

    boost:           1.57.0-0      http://conda.anaconda.org/psi4/linux-64/
    chemps2:         1.5-9         http://conda.anaconda.org/psi4/linux-64/
    gsl:             1.16-1        http://conda.anaconda.org/psi4/linux-64/
    hdf5:            1.8.15.1-2    defaults                                
    iomp5:           15.0.3-7      http://conda.anaconda.org/psi4/linux-64/
    openssl:         1.0.2e-0      defaults                                
    pcmsolver:       1.0.4-3       http://conda.anaconda.org/psi4/linux-64/
    pip:             8.0.1-py27_0  defaults                                
    psi4metapackage: 0.2-py27_1    http://conda.anaconda.org/psi4/linux-64/
    python:          2.7.11-0      defaults                                
    readline:        6.2-2         defaults                                
    setuptools:      19.4-py27_0   defaults                                
    sqlite:          3.9.2-0       defaults                                
    tk:              8.5.18-0      defaults                                
    wheel:           0.26.0-py27_1 defaults                                
    zlib:            1.2.8-0       defaults          
```

* If there's any chance that packages in your primary conda environment might conflict with the newly installed `p4meta` libraries (e.g., `libhdf5.so.9` vs. `libhdf5.so.10`, go ahead and activate the environment.

  ```bash
>>> source activate p4meta
  ```

* Pass the metapackage environment to `setup`.

  ```bash
>>> ./setup --cc icc --cxx icpc --fc ifort --metapackage-dir /path/to/miniconda/envs/p4meta objdir
  ```
  Effectively, the above expands to:
  ```bash
>>> export MPCONDA=/path/to/miniconda/envs/p4meta
>>> ./setup --cc icc --cxx icpc --fc ifort --python $MPCONDA/bin/python --boost-incdir $MPCONDA/include --boost-libdir=$MPCONDA/lib --zlib-dir $MPCONDA --pcmsolver-dir $MPCONDA --chemps2-dir $MPCONDA --gsl-dir $MPCONDA --hdf5-dir $MPCONDA objdir
  ```
  If you still want to turn off certain add-ons, setup will honor that override. The below will use only Boost and PCMSolver from the metapackage.
  ```bash
>>> ./setup --cc icc --cxx icpc --fc ifort --chemps2 off --metapackage-dir /path/to/miniconda/envs/p4meta objdir
  ```

* In the resulting CMake output, the following lines should be present, indicating Psi4 will link to pre-built libraries.

  ```bash
-- Boost version: 1.57.0
-- Found the following Boost libraries:
--   filesystem
--   python
--   regex
--   serialization
--   system
--   timer
--   chrono
--   thread
...
-- Found CHEMPS2: /path/to/miniconda/envs/p4meta/lib/libchemps2.so
...
-- Found PCMSolver: /path/to/miniconda/envs/p4meta/lib/libpcm.so
  ```


