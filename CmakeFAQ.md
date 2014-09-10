Frequently Encountered Problems for CMake Builds
================================================

### <a name="subprocess"></a>subprocess error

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

### <a name="link"></a>Issue

_Problem_:

_Solution_:

---