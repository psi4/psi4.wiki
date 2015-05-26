Obtaining Psi4
==============
<a name="Top">
####Table of Contents
0. [Quiz](#quiz)
0. [Psi3 from SourceForge](#Psi3-from-sourceforge)
0. [Conda Binary](#condabinary)
0. [Tarball from Public GitHub Repository](#tarballpsi4public)
0. [Clone from Public GitHub Repository](#clonepsi4public)
0. [Fork from Public GitHub Repository](#forkpsi4public)
0. [Fork from Private GitHub Repository](#forkpsi4private)

*********************************

### <a name="quiz"></a>Find-the-code Quiz
[Return to top](#Top)

* I just want to run the code. I may tweak the Python, but I’m not developing anything to contribute back to the code base.

  * Provided I still get good, threaded BLAS/LAPACK, I’m willing to sacrifice processor architecture tuning to avoid compiling it myself.

    * I'm on Linux. [Goto Binary](#condabinary)

    * I'm on Mac. Binary forthcoming as soon as I get a chance to work on it. Meanwhile, [Goto ???](#???)

  * I want to compile it myself for best performance on my computer.

    * I'm willing to have minimal dealings with git (e.g., commands ``git clone`` and ``git pull``) in return for easy access in future to new features and bug fixes. [Goto Clone-from-GitHub](#clonepsi4public)

    * I won't deal with this newfangled git. [Goto Tarball-from-GitHub](#tarballpsi4public)

* I want to run *and* develop in Psi4.

  * In keeping with the open-source philosophy, I don't mind my code being as public as Psi4 itself during the development process. [Goto Fork-from-GitHub](#forkpsi4public)

  * I have scientific competitors I want to scoop with a paper from my code. [Goto Fork-from-GitHub-Private](#forkpsi4private)

  * *something about plugins*

* I really like curly braces and/or DBOC, so I want Psi3. [Goto Psi3-from-SourceForge](#psi3sourceforge).

plugin system
version control status
get the code
get updates
contribute back

---

### <a name="condabinary"></a>Conda Binary
[Return to top](#Top)

sdlkfjslk

---

### <a name="Psi3-from-SourceForge"></a>Psi3 from SourceForge
[Return to top](#Top)

_Get Initially_: A tarball of the most recent version (c.2009) of Psi3 (3.4.0) is available from [SourceForge](http://sourceforge.net/projects/psicode/files/psi/3.4.0/)

_Build_: Follow the  ``INSTALL`` file that comes with the distribution. An old computer is probably handy for generating a working executable.

_Get Updates_: Updates are not forthcoming.

_Contribute Back_: This code is not under any development.

---

### <a name="tarballpsi4public"></a>Tarball from Public GitHub Repository
[Return to top](#Top)

sdlkfjslk

---

### <a name="clonepsi4public"></a>Clone from Public GitHub Repository
[Return to top](#Top)

*Get Initially*: The Psi4 repository at https://github.com/psi4/psi4public works like [every other GitHub repo](https://help.github.com/articles/which-remote-url-should-i-use/). Locally, clone as below.

    # use https or ssh
    >>> git clone https://github.com/psi4/psi4public.git

---

### <a name="forkpsi4public"></a>Fork from Public GitHub Repository
[Return to top](#Top)

_Get Initially_: Go to https://github.com/psi4/psi4public, and hit the [Fork](https://help.github.com/articles/fork-a-repo/) button to store a Psi4 repository in your GitHub account. Locally, proceed to clone:

    # replace johndoe
    # use https or ssh
    >>> git clone https://github.com/johndoe/psi4public.git

---

### <a name="forkpsi4private"></a>Fork from GitHub Repository Private Mirror
[Return to top](#Top)

_Get Initially_: E-mail a [Professor-in-charge](http://psicode.org/developers.php) with your situation and your GitHub username to arrange collaborator access to the private GitHub repository. After you've received e-mail from GitHub notifying you've been added to the repo and *are logged in to GitHub*, https://github.com/psi4/psi4 should be accessible. Hit the [Fork](https://help.github.com/articles/fork-a-repo/) button to store a non-public Psi4 repository in your GitHub account without associated fees. Locally, proceed to clone:

    # replace johndoe
    # use https or ssh
    >>> git clone https://github.com/johndoe/psi4.git

---

### <a name="condabinary"></a>Binary
[Return to top](#Top)

sdlkfjslk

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
