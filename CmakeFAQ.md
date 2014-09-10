Frequently Encountered Problems for CMake Builds
================================================
<a name="Top">
####Table of Contents
1. [Subprocess Error](#subprocess)
2. [CMake Command Not Found](#nocmake)
3. [Problems Linking on OS Maverick](#MacProblems)
4. [Boost::MPI Not Found on Parallel Builds](#BoostMPINotFound)
5. [Failure Upon Rerunning configure.cmake](#CMakeFailsWhenRestarting)
6. [Compilation Fails Quickly](#CompFailsOnFirstStep)
7. [Linking psi4 to non-system python on mac](#pyonmac)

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

### <a name="nocmake"></a>Obtaining cmake
[Return to top](#Top)

_Problem_: There is no `cmake` in my path:

    >>> which cmake
    >>>

_Solution_: On Linux, download, build, and install cmake. You may be able to use a package repository, but you'll need at least cmake 2.8.

On Mac, obtain a `dmg` from <http://www.cmake.org/download/>. After the usual Mac installation process, it will install to your `/Applications` folder. `echo $PATH` to see what directories are already in your path. Open CMake.app and then go to "Tools -> Install for Command Line Use". In the latest version you cannot install these links into a protected folder, you must first install them into another folder and then move them to the protected folder using "sudo mv".

Now `cmake` should be available.

    >>>which cmake
    /Users/johndoe/bin/cmake

Note: if you do not have root access, do not want to modify your path, or simply want to specify the exact version of cmake for `configure.cmake` to use, pass the flag: `--with-cmake="/path/to/cmake` to `configure.cmake`.

---

### <a name="MacProblems"></a> Linking with OS Maverick
[Return to top](#Top)

_Problem_:On Macs, the following problem has been encountered by some users with the Maverick operating system:

    Undefined symbols for architecture x86_64:
            "boost::python::objects::function_object(boost::python::objects::py_function const&, std::pair const&)", referenced from:
    boost::python::api::object boost::python::detail::make_function_aux, mpl_::int_ >(void ()(int, double),            boost::python::default_call_policies const&, boost::mpl::vector3 const&,      std::pair<boost::python::detail::keyword const, boost::python::detail::keyword const*> const&, mpl_::int_) in export_benchmarks.cc.o
    boost::python::api::object boost::python::detail::make_function_aux, mpl_::int_ >(void ()(int, double,   int), boost::python::default_call_policies const&, boost::mpl::vector4 const&, std::pair<boost::python::detail::keyword const, boost::python::detail::keyword const*> const&, mpl_::int_) in  export_benchmarks.cc.o
 
_Solution_:  A definite solution is still pending, but at least one user has noted success after "wiping out the build and starting again".  Another user has expressed success after completely reinstalling `/usr/local` with homebrew.

---

### <a name="BoostMPINotFound"></a> Boost::MPI is not found
[Return to top](#Top)

_Problem_:  When compiling with MPI compatibility, Boost::MPI is not found (if someone could post the actual error message here that would be great).

_Solution_:  With the new requirement of boost::mpi (if and only if you specify `--with-mpi`) a sort of data-race can occur while compiling in parallel.  Essentially, compiling Psi4 takes less time than compiling Boost::MPI, causing the linking of Psi4 to crash when it tries to find it.  For the time being, the solution is to simply wait for Boost to finish compiling (by default all threads finish what they are doing, when one aborts.  So the thread compiling boost will finish when the one linking crashes) then restart the compilation.  Because all of the objects have been made, all that remains is linking, which shouldn't take more than a couple of seconds.  In the future the build should be finagled so that all processes go to building boost first, and then build Psi4.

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

_Solution_: Confirm that the python linked to psi4 is still the system/Frameworks version.

    >>> otool -L ../objdir6/bin/psi4 
    ../objdir6/bin/psi4:
	    /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)
	    /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate (compatibility version 1.0.0, current version 4.0.0)
	    /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 744.19.0)
	    /System/Library/Frameworks/Python.framework/Versions/2.7/Python (compatibility version 2.7.0, current version 2.7.2)
	    /usr/lib/libstdc++.6.dylib (compatibility version 7.0.0, current version 56.0.0)

to be continued ...

---

### <a name="link"></a>Issue 
[Return to top](#Top)

_Problem_:

_Solution_:

---