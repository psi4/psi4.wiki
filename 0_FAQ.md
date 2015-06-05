Frequently Encountered Problems for CMake Builds
================================================
<a name="Top">
####Table of Contents
(move any of the below up once they've been confirmed to happen with new build system)

0. [How to see the actual compiling commands (or errors) with ``cmake``](#cmakeverbose)
0. [How to get ``vi`` to highlight git's merge conflict syntax](#vigitmerge)
0. [How to see what ``setup`` and ``cmake`` commands are active for the object directory](#setupobjdir)
0. [How to change the scratch location for compiling LibInt and LibDeriv](#libintscratch)
0. [How to get ``cmake`` on a Mac](#getcmakemac)
0. [How to install elsewhere than ``/usr/local/psi4``](2_Planning#how-to-install-elsewhere-than-usrlocalpsi4)
0. [How to configure code to use high angular momentum basis sets](2_Planning#how-to-configure-code-to-use-high-angular-momentum-basis-sets)
0. [How to see what build configuration options are available](2_Planning#how-to-see-what-build-configuration-options-are-available)
0. [How to set CMake and Preprocessor options through the ``setup`` script](2_Planning#how-to-set-cmake-and-preprocessor-options-through-the-setup-script)
0. [How to compile for debugging](2_Planning#how-to-compile-for-debugging)
0. [How to compile elsewhere than ``$top-level-psi4-dir/objdir``](2_Planning#how-to-compile-elsewhere-than-top-level-psi4-dirobjdir)
0. [How to fix error ``RuntimeError: value for ERI``](2_Planning#how-to-fix-error-runtimeerror-value-for-eri)

####Table of Contents (old pre-robertodr cmake)
<!--0. [Subprocess Error](#subprocess)-->
0. [Problems Linking on OS Maverick](#MacProblems)
0. [Boost Not Found on Parallel Builds](#BoostNotFound)
0. [Failure Upon Rerunning configure.cmake](#CMakeFailsWhenRestarting)
0. [Compilation Fails Quickly](#CompFailsOnFirstStep)
0. [Linking psi4 to non-system python on mac](#pyonmac)
0. [Thread Error on `import psi4`](#psi4sopylib)
0. [CMake Test Suite Fails](#CTestFail)
0. [How to Make a Plugin](#plugins)
0. [How to Run Tests](#tests)
0. [Python Thread Error with CSX](#babel1)

*********************************

### <a name="subprocess"></a>subprocess error
[Return to top](#Top)

_Problem_: Upon executing ``configure.cmake``, you get (``subprocess`` is the key clue):

    Traceback (most recent call last):
      File "../configure.cmake", line 290, in <module>
        execute(args)
      File "../configure.cmake", line 15, in execute
        process = subprocess.Popen(command)
      File "/Users/johndoe/anaconda/lib/python2.7/subprocess.py", line 710, in __init__
        errread, errwrite)
      File "/Users/johndoe/anaconda/lib/python2.7/subprocess.py", line 1327, in _execute_child
        raise child_exception
        OSError: [Errno 2] No such file or directory

_Solution_: The ``cmake`` executable is not in your path. See [here](#nocmake)

---

### <a name="getcmakemac"></a>How to get ``cmake`` on a Mac
[Return to top](#Top)

_Problem_: There is no `cmake` in my path:

    >>> which cmake
    >>>

_Solution_: On Mac, obtain a `dmg` from <http://www.cmake.org/download/>. After the usual Mac installation process, it will install to your `/Applications` folder. `echo $PATH` to see what directories are already in your path. Open CMake.app and then go to ``Tools -> Install for Command Line Use``. In the latest version you cannot install these links into a protected folder, you must first install them into another folder and then move them to the protected folder using ``sudo mv``.

Now `cmake` should be available.

    >>>which cmake
    /Users/johndoe/bin/cmake

If you do not have root access, do not want to modify your path, or simply want to specify the exact version of CMake, use ``setup --cmake /path/to/cmake/executable``.

---

### <a name="MacProblems"></a> Linking with OS Maverick
[Return to top](#Top)

_Problem_:On Macs, the following problem has been encountered by some users with the Maverick operating system:

    Undefined symbols for architecture x86_64:
            "boost::python::objects::function_object(boost::python::objects::py_function const&, std::pair const&)", referenced from:
    boost::python::api::object boost::python::detail::make_function_aux, mpl_::int_ >(void ()(int, double),            boost::python::default_call_policies const&, boost::mpl::vector3 const&,      std::pair<boost::python::detail::keyword const, boost::python::detail::keyword const*> const&, mpl_::int_) in export_benchmarks.cc.o
    boost::python::api::object boost::python::detail::make_function_aux, mpl_::int_ >(void ()(int, double,   int), boost::python::default_call_policies const&, boost::mpl::vector4 const&, std::pair<boost::python::detail::keyword const, boost::python::detail::keyword const*> const&, mpl_::int_) in  export_benchmarks.cc.o
 
_Solution_:  A definite solution is still pending, but at least one user has noted success after "wiping out the build and starting again".  Another user has expressed success after completely reinstalling `/usr/local` with homebrew.

There is growing suspicion that this error occurs upon building with macports gcc/g++ but linking with system gnu libraries. Run `otool -L bin/psi4` on the binary to see if suspicious. Solution in this case is to hide macports from the build (proven to work) or add sufficient library paths to persuade the build to find macports libraries (untested).

---

### <a name="BoostNotFound"></a> Boost is not found
[Return to top](#Top)

_Problem_:  When compiling in parallel (with `make -j n` and n>1), it is possible that at the linking stage of Psi4, Boost will not be found (if someone could post the actual error message here that would be great).

_Solution_:  This stems from a sort of data-race.  Essentially under certain conditions compiling Psi4 takes less time than compiling Boost, causing the linking of Psi4 to crash.  For the time being, the solution is to simply wait for Boost to finish compiling (by default all threads finish what they are doing, when one aborts), then restart the compilation.  Because all of the objects have already been made, all that remains is linking, which shouldn't take more than a couple of seconds.  In the future the build should be finagled so that all processes go to building Boost first, and then, after Boost is built, they should build Psi4.

If attempting to use a Boost installation provided by HomeBrew on the mac, be sure to install "boost-python" instead of the "boost" package.
---

### <a name="CMakeFailsWhenRestarting"></a> CMake Fails when restarting a build
[Return to top](#Top)

_Problem_: As the title implies, running `configure.cmake` again leads to an error that says something like: "compiler variable has changed" (again actual error message would be great).

_Solution_:  If you passed `gcc`,`g++`, and/or `gfortran` in via the `--with-cc`, `--with-cxx`, and `-with-f77` flags respectively, and they are the same compilers CMake finds when it queues the default compilers, you will get an error that some fundamental default variables have changed and CMake needs to be rerun.  You can either rerun it, or skip passing the flags. I recommend the latter, so that the problem does not persist.

---

### <a name="CompFailsOnFirstStep"></a> Fast compiling fail 
[Return to top](#Top)

_Problem_:  CMake fails to find an OpenMP flag, even though you know you have one, or the build crashes on the first file.  Both of these problems are indicative of a bad compiling command.

_Solution_: Make sure you are not passing `--with-opt` and `-with-cxx-flags="-O2 -static"` as this passes the optimization flags to the compiler twice and it crashes.  The preferred method is to use the `--with-opt` flag in case, what is deemed the optimal settings, changes later.  If that still is not the problem set the environment variable `VERBOSE=1` and compile again.  This variable will show the actual compiling commands (i.e `g++ -c MyAwesomeFile.cc`).

---

### <a name="pyonmac"></a>Linking psi4 to non-system python on mac 
[Return to top](#Top)

_Problem_: You pass a non-system python to `configure.cmake` via `--with-python=/Users/johndoe/anaconda/bin/python`. Psi4 builds and runs tests without a problem, but it's not actually running the non-system python (to confirm, in a psi4 input file, try loading a module (say, scipy) that the non-system python has but the system python hasn't).

Confirm that the python linked to psi4 is still the system/Frameworks version. From the object directory: 

    >>> otool -L bin/psi4 
    bin/psi4:
	    /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)
	    /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate (compatibility version 1.0.0, current version 4.0.0)
	    /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 744.19.0)
	    /System/Library/Frameworks/Python.framework/Versions/2.7/Python (compatibility version 2.7.0, current version 2.7.2)
	    /usr/lib/libstdc++.6.dylib (compatibility version 7.0.0, current version 56.0.0)

_Quick Solution_: Make sure that your default python is anaconda and from the object directory containing a built psi4 executable execute the following with appropriate `johndoe` substitutions. After this, making a test case, running psi4, and running <https://github.com/dgasmith/psi4numpy> should work.

    >>> install_name_tool -change /System/Library/Frameworks/Python.framework/Versions/2.7/Python /Users/johndoe/anaconda/lib/libpython2.7.dylib bin/psi4

    >>> export PYTHONHOME=/Users/johndoe/anaconda

_Detailed Solution_: 
Make sure that your default python is anaconda and from the object directory make a test case, watch it fail, and confirm that the failure is due to `urandom`.

    >>> which python
    /Users/johndoe/anaconda/bin/python

    >>> make mints1
    Test project /Users/johndoe/linux/psi4/objdir/tests
        Start 40: mints1
    1/1 Test #40: mints1 ...........................***Failed    7.49 sec

    >>> cat tests/Testing/Temporary/LastTest.log 
    Start testing: Sep 11 01:41 EDT
    ----------------------------------------------------------
    40/243 Testing: mints1
    40/243 Test: mints1
    Command: "/Users/johndoe/anaconda/bin/python" "/Users/johndoe/linux/psi4/tests/runtest.py"    "/Users/johndoe/linux/psi4/tests/mints1/input.dat" "/Users/johndoe/linux/psi4/objdir/testresults.log" "false" "/Users/johndoe/linux/psi4" "/Users/johndoe/linux/psi4/objdir/tests/mints1/output.dat" "/Users/johndoe/linux/psi4/objdir/bin/psi4"
    Directory: /Users/johndoe/linux/psi4/objdir/tests/mints1
    "mints1" start time: Sep 11 01:41 EDT
    Output:
    ----------------------------------------------------------
    Traceback (most recent call last):
      File "/Users/johndoe/linux/psi4/lib/python/inputparser.py", line 35, in <module>
        import random
      File "/Users/johndoe/anaconda/lib/python2.7/random.py", line 47, in <module>
        from os import urandom as _urandom
    ImportError: cannot import name urandom
    Exit Status: infile ( 1 ); autotest ( None ); overall ( 1 )
    <end of output>
    Test time =   7.49 sec
    ----------------------------------------------------------
    Test Failed.
    "mints1" end time: Sep 11 01:41 EDT
    "mints1" time elapsed: 00:00:07
    ----------------------------------------------------------

You confirmed previously with `otool -L` that your psi4 executable was linked against system python. Now we'll switch it to linking against anaconda python, make the test case again, and watch it fail again with a different error, involving `site`. 

    >>> install_name_tool -change /System/Library/Frameworks/Python.framework/Versions/2.7/Python /Users/johndoe/anaconda/lib/libpython2.7.dylib bin/psi4 

    >>> otool -L bin/psi4 
    bin/psi4:
        /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)
        /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 744.19.0)
        /Users/johndoe/anaconda/lib/libpython2.7.dylib (compatibility version 2.7.0, current version 2.7.2)
        /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate (compatibility version 1.0.0, current version 4.0.0)
        /usr/lib/libstdc++.6.dylib (compatibility version 7.0.0, current version 56.0.0)

    >>> make mints1
    Test project /Users/johndoe/linux/psi4/objdir/tests
        Start 40: mints1
    1/1 Test #40: mints1 ...........................***Failed    1.34 sec

    >>> cat tests/Testing/Temporary/LastTest.log 
    Start testing: Sep 11 02:12 EDT
    ----------------------------------------------------------
    40/243 Testing: mints1
    40/243 Test: mints1
    Command: "/Users/johndoe/anaconda/bin/python" "/Users/johndoe/linux/psi4/tests/runtest.py"    "/Users/johndoe/linux/psi4/tests/mints1/input.dat" "/Users/johndoe/linux/psi4/objdir/testresults.log" "false" "/Users/johndoe/linux/psi4" "/Users/johndoe/linux/psi4/objdir/tests/mints1/output.dat" "/Users/johndoe/linux/psi4/objdir/bin/psi4"
    Directory: /Users/johndoe/linux/psi4/objdir/tests/mints1
    "mints1" start time: Sep 11 02:12 EDT
    Output:
    ----------------------------------------------------------
    Could not find platform independent libraries <prefix>
    Could not find platform dependent libraries <exec_prefix>
    Consider setting $PYTHONHOME to <prefix>[:<exec_prefix>]
    ImportError: No module named site
    Exit Status: infile ( 1 ); autotest ( None ); overall ( 1 )
    <end of output>
    Test time =   1.34 sec
    ----------------------------------------------------------
    Test Failed.
    "mints1" end time: Sep 11 02:12 EDT
    "mints1" time elapsed: 00:00:01
    ----------------------------------------------------------

One final step (this is the unsavory one). Take your environment variable `PYTHONHOME` and set it to the anaconda location. This essentially disables system python and forces use of anaconda python (completely reversible with `unset PYTHONHOME`, of course). Make the test again, watch it pass, and enjoy mixing psi4, numpy, scipy to your heart's content.

    >>> echo $PYTHONHOME

    >>> python-config --prefix
    /Users/johndoe/anaconda

    >>> export PYTHONHOME=/Users/johndoe/anaconda

    >>> make mints1
    Test project /Users/johndoe/linux/psi4/objdir/tests
        Start 40: mints1
    1/1 Test #40: mints1 ...........................   Passed    0.41 sec

Finally, a recap of the good settings:

    >>> which python
    /Users/johndoe/anaconda/bin/python

    >>> otool -L bin/psi4 
    bin/psi4:
        /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)
        /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 744.19.0)
        /Users/johndoe/anaconda/lib/libpython2.7.dylib (compatibility version 2.7.0, current version 2.7.2)
        /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate (compatibility version 1.0.0, current version 4.0.0)
        /usr/lib/libstdc++.6.dylib (compatibility version 7.0.0, current version 56.0.0)

        >>> echo $PYTHONHOME
        /Users/johndoe/anaconda

_Background_: System python and anaconda python handle linking differently. Most notably from comparing the below, system python uses absolute paths while anaconda python doesn't specify full paths and uses `@loader_path` to select the python library from the python executable. As far as building psi4 from a C++ background, the full path to libraries that system python uses seems the right approach, but anaconda considers the relative approach as a feature. See links below for helpful discussions on this issue. As the psi4 developers learn about python environments and module packaging and distributed binaries, I daresay we'll come around to the anaconda view, but for the present, use the hack above.

System python

    >>> /usr/bin/python-config --ldflags
    -L/System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/config -ldl -framework CoreFoundation -lpython2.7 -u _PyMac_Error /System/Library/Frameworks/Python.framework/Versions/2.7/Python

    >>> otool -L /usr/bin/python
    /usr/bin/python:
        /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 744.12.0)
        /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)

    >>> otool -L /usr/bin/../lib/libpython2.7.dylib 
    /usr/bin/../lib/libpython2.7.dylib:
        /System/Library/Frameworks/Python.framework/Versions/2.7/Python (compatibility version 2.7.0, current version 2.7.2)
        /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)

Anaconda python

    >>> /Users/johndoe/anaconda/bin/python-config --ldflags
    -ldl -framework CoreFoundation -lpython2.7 -u _PyMac_Error

    >>> otool -L /Users/johndoe/anaconda/bin/python
    /Users/johndoe/anaconda/bin/python:
        @loader_path/../lib/libpython2.7.dylib (compatibility version 2.7.0, current version 2.7.0)
        /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 111.0.0)
        /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 476.0.0)
        /usr/lib/libgcc_s.1.dylib (compatibility version 1.0.0, current version 1.0.0)

    >>> otool -L /Users/johndoe/anaconda/bin/../lib/libpython2.7.dylib 
    /Users/johndoe/anaconda/bin/../lib/libpython2.7.dylib:
        libpython2.7.dylib (compatibility version 2.7.0, current version 2.7.0)
        /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 111.0.0)
        /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 476.0.0)
        /usr/lib/libgcc_s.1.dylib (compatibility version 1.0.0, current version 1.0.0)

Useful pages

* <https://groups.google.com/a/continuum.io/forum/#!topic/anaconda/fUpqjkK5jEI>
* <https://groups.google.com/a/continuum.io/forum/#!msg/anaconda/m9FFwDJIhH8/RNl88vM2BDgJ>

---

### <a name="psi4sopylib"></a>Thread Error on `import psi4`
[Return to top](#Top)

_Problem_: You build the `bin/psi4.so` standalone python module (as opposed to the `bin/psi4` executable), but upon loading it in python, get the `thread` error below.

    >>> python 
    Python 2.7.7 |Anaconda 2.0.1 (x86_64)| (default, Jun  2 2014, 12:48:16) 
    >>>> import sys
    >>>> sys.path.append('./bin')
    >>> import psi4
    Fatal Python error: PyThreadState_Get: no current thread
    Abort trap: 6

_Solution_: Same as [here](#pyonmac). You're loading psi4 into a non-system python that `psi4.so` isn't linked against. Change the python library as below.

    >>> otool -L bin/psi4.so
    bin/psi4.so:
	    ../../../bin/psi4.so (compatibility version 0.0.0, current version 0.0.0)
	    /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)
	    /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate (compatibility version 1.0.0, current version 4.0.0)
	    /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 744.19.0)
	    /System/Library/Frameworks/Python.framework/Versions/2.7/Python (compatibility version 2.7.0, current version 2.7.2)
	    /usr/lib/libstdc++.6.dylib (compatibility version 7.0.0, current version 56.0.0)

    >>> install_name_tool -change /System/Library/Frameworks/Python.framework/Versions/2.7/Python /Users/johndoe/anaconda/lib/libpython2.7.dylib bin/psi4.so 

    >>> python
    Python 2.7.7 |Anaconda 2.0.1 (x86_64)| (default, Jun  2 2014, 12:48:16) 
    >>>> import sys
    >>>> sys.path.append('./bin')
    >>>> import psi4
    >>>> help(psi4)

    >>> otool -L bin/psi4.so 
    bin/psi4.so:
        ../../../bin/psi4.so (compatibility version 0.0.0, current version 0.0.0)
        /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)
        /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate (compatibility version 1.0.0, current version 4.0.0)
        /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 744.19.0)
        /Users/johndoe/anaconda/lib/libpython2.7.dylib (compatibility version 2.7.0, current version 2.7.2)
        /usr/lib/libstdc++.6.dylib (compatibility version 7.0.0, current version 56.0.0)

---

### <a name="CTestFail"></a>CMake Test Suite Fails
[Return to top](#Top)

_Problem_:  An output similar to:

 ```
 Test project /your/path/2/psi4/build/directory/tests
      Start  5: castup1
 1/72 Test  #5: castup1 ..........................***Failed    0.12 sec
      Start  6: cc1
 2/72 Test  #6: cc1 ..............................***Failed    0.07 sec
      Start  7: cc2
 3/72 Test  #7: cc2 ..............................***Failed    0.07 sec
      Start  8: cc3
 4/72 Test  #8: cc3 ..............................***Failed    0.07 sec
      Start  9: cc4
 5/72 Test  #9: cc4 ..............................***Failed    0.07 sec
      Start 10: cc8
 6/72 Test #10: cc8 ..............................***Failed    0.07 sec
      Start 11: cc8a
 7/72 Test #11: cc8a .............................***Failed    0.11 sec
      Start 12: cc12
 8/72 Test #12: cc12 .............................***Failed    0.07 sec
      Start 13: cc15
 9/72 Test #13: cc15 .............................***Failed    0.08 sec
      Start 14: cc16
10/72 Test #14: cc16 .............................***Failed    0.07 sec
```

_Solution_:  In your build directory is a file: `<build_dir>/tests/Testing/Temporary/LastTest.log` or `<build_dir>/tests/Testing/Temporary/LastTest.log.tmp` depending on whether the last test was interrupted and a few other factors.  Either way, this file should contain CMake's testing output, as well as everything that was printed to the screen.  If this file does not exist, ensure that you are running the tests correctly (See: [How to Run Tests](#tests) )

---


### <a name="plugins"></a> How to use plugins
[Return to top](#Top)

_Problem_: You can't figure out how to use plugins.

_Solution_:

To make a plugin after compiling Psi4 with the "--with-plugins" flag (on by default) go to the directory where you would like your plugin folder to be created and type (assuming the Psi4 executable is in your path):

```bash
psi4 --new-plugin <plugin-name> <optional-plugin-template>
```

Important::Make sure you give your plugin a descriptive name, as bland names like: test, plugin, etc. may cause conflicts with existing targets (in the previous two cases the target for launching the entire test set, and the one for building the library that will control your plugin).


Now in the directory Psi4 created for your plugin you can modify the source files, add more, or do whatever.  Once you are done simply run:

```bash
make
```

in your plugin directory.

---

### <a name="tests"></a> How to Run the Tests
[Return to top](#Top)

_Problem_: You can't figure out how to run the tests.

_Solution_:

For the most part nothing has changed with respect to how the test suite is run.  There are four test options: "quicktests", "tests", "longtests", and "test".  The last target is defined by default by CMake and corresponds to the union of the three previous targets.  "quicktests" is the target I suspect most people have run in the past.  "tests" is "quicktests" plus some other tests.  And "longtests" runs a handful of tests deemed too long to run as part of "tests"; however, in my experience they are not horrendously long, so specifying "test" instead of "tests" isn't a big deal.  In the build directory type

```bash
make <test-set-you-want-to-run>
```

currently only the "test" target can be run in parallel.  This is done by:

```bash
make test ARGS=-j6
```

where 6 should be substituted for whatever number of processors you prefer to use.

---

### <a name="bable1"></a>Python Thread Error with CSX
[Return to top](#Top)

_Problem_: While trying to write CSX files (``psi4.set_global_option('WRITE_CSX', 'TRUE')`` in ``.psi4rc`` or ``write_csx true`` in input), you get the following:

```bash
Fatal Python error: PyThreadState_Get: no current thread
Abort trap: 6
```

_Solution_: Check that the python OpenBabel library exists (``/Users/johndoe/psi4/objdir/lib/python2.7/site-packages/_openbabel.so``). If this doesn't, that's another problem beyond the scope of this item. Check that this shared library is findable through ``PYTHONPATH`` (``export PYTHONPATH=/Users/johndoe/psi4/objdir/lib/python2.7/site-packages:$PYTHONPATH``). Check that OpenBabel and Psi4 are built against the same python through ``otool -L``.:

```bash
>>> otool -L /Users/johndoe/psi4/objdir/lib/python2.7/site-packages/_openbabel.so 
/Users/johndoe/psi4/objdir/lib/python2.7/site-packages/_openbabel.so:
	/System/Library/Frameworks/Python.framework/Versions/2.7/Python (compatibility version 2.7.0, current version 2.7.6)
	/Users/johndoe/psi4/objdir/lib/libopenbabel.4.dylib (compatibility version 4.0.0, current version 4.0.0)
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1197.1.1)
	/usr/lib/libz.1.dylib (compatibility version 1.0.0, current version 1.2.5)
	/usr/lib/libc++.1.dylib (compatibility version 1.0.0, current version 120.0.0)
>>> otool -L bin/psi4
bin/psi4:
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1213.0.0)
	/System/Library/Frameworks/Python.framework/Versions/2.6/Python (compatibility version 2.6.0, current version 2.6.9)
	/System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libLAPACK.dylib (compatibility version 1.0.0, current version 1.0.0)
	/System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libBLAS.dylib (compatibility version 1.0.0, current version 1.0.0)
	/usr/lib/libc++.1.dylib (compatibility version 1.0.0, current version 120.0.0)
```

If Pythons are different, change one so they match.

```bash
>>> install_name_tool -change /System/Library/Frameworks/Python.framework/Versions/2.6/Python /System/Library/Frameworks/Python.framework/Versions/2.7/Python bin/psi4
>>> otool -L bin/psi4
bin/psi4:
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1213.0.0)
	/System/Library/Frameworks/Python.framework/Versions/2.7/Python (compatibility version 2.6.0, current version 2.6.9)
	/System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libLAPACK.dylib (compatibility version 1.0.0, current version 1.0.0)
	/System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libBLAS.dylib (compatibility version 1.0.0, current version 1.0.0)
	/usr/lib/libc++.1.dylib (compatibility version 1.0.0, current version 120.0.0)
```

---

### <a name="cmakeverbose"></a>How to see the actual compiling commands (or errors) with ``cmake``?
[Return to top](#Top)

CMake by default hides a lot of useful debugging information to make the compilation cleaner. Issue ``make VERBOSE=1`` to display the full compilation commands and errors.

---

### <a name="vigitmerge"></a>How to get ``vi`` to highlight git's merge conflict syntax?
[Return to top](#Top)

Edit your ``~/.vimrc`` file to include the lines below. Hitting the ``F7`` key will toggle highlighting of git's conflict markers.

    >>> cat ~/.vimrc
    set hlsearch
    map <F7> :/\(<<<<<<<\\|=======\\|>>>>>>>\)<CR>

---

### <a name="setupobjdir"></a>How to see what ``setup`` and ``cmake`` commands are active for the object directory?
[Return to top](#Top)

In your object directory, examine the contents of file ``setup_command``.

    >>> cat setup_command
    # setup command was executed 06-February-2015 16:04:22
    ../setup --type debug --plugins on

    # cmake command generated by this setup command was: 
    #  cmake  -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DENABLE_MPI=OFF -DENABLE_SGI_MPT=OFF -DENABLE_OMP=ON -DENABLE_VECTORIZATION=OFF -DENABLE_CSR=OFF -DENABLE_SCALAPACK=OFF -DENABLE_SCALASCA=OFF -DENABLE_UNIT_TESTS=OFF -DENABLE_STATIC_LINKING=OFF -DENABLE_PLUGINS=ON -DENABLE_LIBERD=OFF -DENABLE_JKFACTORY=OFF -DENABLE_GPU_DFCC=OFF -DENABLE_DUMMY_PLUGIN=OFF -DENABLE_PCMSOLVER=OFF -DENABLE_CXX11_SUPPORT=ON -DLIBINT_OPT_AM=5 -DEXECUTABLE_SUFFIX= -DCMAKE_INSTALL_PREFIX=/usr/local/psi4 -DCMAKE_BUILD_TYPE=debug /Users/johndoe/psi4

---
### <a name="libintscratch"></a>How to change the scratch location for compiling LibInt and LibDeriv
[Return to top](#Top)

ATTN: the procedure described in the following paragraph existed with Makefile but seems to have gotten lost in CMake. need to revive?

The libint integrals library creates rather large files (multiple GB) during compilation, especially if higher angular momentum functions are enabled. These are normally written to directory ``/tmp``, which on some computers may be too small. Alternatively, the user can specify a location for these files by setting the environmental variable ``$PSI_SCRATCH`` (if this is not set, ``$SCRATCH`` will also be checked). These files should be written to a local disk (not a network-mounted NFS share) if possible, otherwise the compilation may be very slow.

---
### <a name="link"></a>Issue 
[Return to top](#Top)

_Problem_:

_Solution_:

---