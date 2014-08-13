<a name="Top">
####Table of Contents
1. [Introduction](#Introduction)
2. [Define Variables](#Define Variables)
3. [Compilation Commands](#Compilation Commands)
  1. [GNU make](#GNU Make)
  2. [Cmake](#CMAKE)
      1. [Known Issues](#CMAKEIssues)
4. [Troubleshooting](#Troubleshooting)
   1. [Undefined References](#UndRef)
   2. [General Advice](#GenAdv)
5. [How to do stuff you did with GMake with CMAKE](#CMAKEisbetter)
   1. [Using Plugins](#plugins)
   2. [Running Tests](#tests)

<a name="Introduction"/>
## Introduction
[Return to top](#Top)

As of writing (6-10-2014) Psi4 supports two build methods: GNU make and Cross Platform make (i.e. cmake).  The former of these is already well documented in the Psi4 manual, the latter is not.  The purpose of this wiki is largely to help install Psi4 with cmake, but since the process will be very similar, aside from what you have to call things, I have included the instructions for GNU make here as well.

If everything is in the standard places, and you want Psi4 to be installed in standard places, these builds should go off without a hitch.  Of course in 99.9% of cases, life isn't that simple and likely you suffer from  problems associated with "intelligently" designed systems such as: having include files in `/usr/lib`, libraries in `/tmp`, you don't have root access, or...  Regardless of why you can't just do a normal GNU make build (which is, in case you forgot):

```bash
autoconf
mkdir build
cd build
../configure
make
make install
```

or the cmake equivalent:

```bash
mkdir build
cd build
../configure.cmake 
make
make install
```

this wiki is here to help you.  

Before we start, let me give you my personal recommendation, which is to create a bash script (or whatever scripting language/shell you want) for the commands that follow, so that as you get further in the build, you do not have to remember how you solved previous problems.  Additionally, it makes it very easy to replicate your build if something goes wrong.  I will assume you have taken this advice, are using bash, and are in a Linux like environment.  However, I am not using any super tricky bash commands, so you should be able to translate, via inspection, to whatever language you prefer.  Perhaps someone more versed in compiling in other operating systems can add comments pertaining to how the instructions change for those things.

All of the Psi4 files live in some directory, which we term the top-level directory.  Your compilation script should live just inside this directory and should be called from this directory.  The basic outline of this script will be set some variables, make a build directory, and then call the appropriate build commands.

<a name="Define Variables"/>
##Define Variables
[Return to top](#Top)

The very first thing you should worry about is your compiler.  Psi4 is written entirely in C and C++; however, due to interfacing issues with BLAS/LAPACK or if you are compiling ERD, you may/will need a Fortran compiler as well.  If you can find your C and C++ compilers, the Fortran one should be there too, so for simplicity just get the Fortran one while you are there.  Likely you have such compilers in `/usr/bin` and (c)make will find them by default.  On a Linux box these compilers will likely be gcc, g++, and gfortran; however, if you don't want to use these compilers because you for example have access to the Intel compilers (which produce way faster binaries) or maybe you want to use the MPI wrappers (you really do want to start doing this or you will be missing out on lots of awesomeness).  Regardless start a script, and add something like this to it:

```bash
#!/bin/sh
#The C compiler
CCOMP=/path/to/C/Compiler
#The C++ compiler
CPPCOMP=/path/to/C++/Compiler
#The Fortran compiler
FORTCOMP=/path/to/Fortran/Compiler
```
of course you should replace these, and the following paths with the ones for your machine.

All script commands are assumed to be in the same file as the one you just started, so I will not keep reprinting what is already in the file, just what you should be adding at each step.  Now let's worry about where do you want Psi4 to install the basis sets, python scripts, executables, and other goodies to?  By default this will be `/usr/local/psi`.  I will call this PSIPREFIX, so add

```bash
#Where the final executables, basis sets, etc. go
PSIPREFIX=/path/to/psiprefix
``` 

Next, let's worry about Boost.  Psi4 uses Boost pretty intimately and will build Boost for you if it can't find Boost, thus this step is only required if Psi4 fails to build Boost for you (highly unlikely) or you already have Boost installed on your system and are paranoid about space (or more likely, want to use that version because it is highly optimized for your architecture already, like by the supercomputer you are building on).  A Boost instillation is typically setup with some top level directory, which we call BOOST_ROOT.  Inside BOOST_ROOT is then typically a directory `BOOST_ROOT/lib` and a directory `BOOST_ROOT/include/boost`.  For the former case that whole path will be your BOOSTLIB variable, whereas for the latter only `BOOST_ROOT/include` will be your boost include path

```bash
BOOSTROOT=/path/to/top/directory/of/Boost
BOOSTLIB=${BOOSTROOT}/lib
BOOSTINC=${BOOSTROOT}/include
```

Next, let's worry about BLAS and LAPACK.  If you are using Intel compilers these both fall under MKL.  The actual Psi4 configure flags want the command as it will be written on the compiler line.  In particular if you are using MKL (probably also for other BLAS distributions as well) note that there will typically be two options for all of these, one for 32-bit architectures and one for 64-bit architectures, make sure you choose the appropriate one.  Again we need the includes and the libraries:

```bash
BLASLIB="-L/path/to/blas/lib -lblas -libs -lto -llink -lagainst"
#If your blas lib is mkl uncomment this line:
#BLASLIB="-L/path/to/mkl -mkl"
BLASINC=/path/to/blas/include
LAPACKLIB="-L/path/to/lapack/lib -llapack -libs -lto -link -lagainst"
#If your lapack lib is mkl uncomment this line:
#LAPACKLIB=${BLASLIB}
LAPACKINC=/path/to/lapack/include
```

Finally, we need to a version of Python to link against.  Likely you will have one in +/usr/bin/+ that will be appropriate, but if that one is too old, or you just want to use a different one, set that here.  This time we need an executable, libraries, and includes.  My python distribution actually installs the includes into a sub directory of `include/python2.7`, unlike boost, we need to grab the python2.7 part in this case.  For the libraries it creates a directory `lib/python2.7`, but the main python library (libpython2.7.so) is actually not in that subdirectory but in `lib/` so we do not include the python2.7 part of `lib/python2.7`.

```bash
PYTHONEXE=/path/to/python/executable
PYTHONLIB=/path/to/python/lib
PYTHONINC=/path/to/python/includes
```

<a name="Compilation Commands"/>
##Compilation Commands
[Return to top](#Top)

Now we just need the actual compile commands in our script.  Regardless of whether we are doing make or cmake, we should make a directory that will contain our objects that is *not* the top-level directory.  Typically this is instead a subdirectory named build or something more descriptive like GNUbuild.  Let's call it build:

```bash
BUILDDIR=build
#If our build directory does not exist make it
if [ ! -d ${BUILDDIR} ]; then
   mkdir ${BUILDDIR}
fi
```

<a name="GNU Make"/>
### GNU Make
[Return to top](#Top)

Here is where the compilations between make and cmake differ.  Focusing on make first:

```bash
#Generate the configure file using autoconf
autoconf
#Switch to the build directory
cd ${BUILD}
#This is all of our includes
ALLINCS="-I${BLASINC} -I${LAPACKINC} -I${PYTHONINC}"
#Set our python environment variable
export PYTHON="${PYTHONEXE}"
#Run the generated configure file with our choosen options
#Note "\" characters allow bash commands to be split across lines 
#for easier reading
#Last line is the recommended Psi4 optimization flags
../configure PYTHON=${PYTHONEXE} \
             --prefix="${PSIPREFIX}" \
             --with-cc="${CCOMP}" \
             --with-cxx="${CPPCOMP}" \
             --with-fc="${FORTCOMP}" \
             --with-boost="${BOOSTINC}" \
             --with-boost-libdir="${BOOSTLIB}" \
             --with-blas="${BLASLIB}" \
             --with-lapack="${LAPACKLIB}" \
             --with-incdirs="${ALLINCS}" \
             --with-libdirs="-L${PYTHONLIB}" \
             --with-opt='-O2 -static -no-prec-div'
#Of course configuration will go off without a hitch so we now
#go ahead and make, make install (-j N means using N processors FYI)
make -j 6
make -j 6 install
```

<a name="CMAKE"/>
###Cmake
[Return to top](#Top)

There is a nice wrapper that takes a configure like syntax and sets the cmake run up for us.  Note that there are a few minor syntax changes. The biggest change is that if your BLAS/LAPACK distribution is not one library, you are stuck passing the BLAS library as a linker flag.  Our script looks
like:

```bash
#Switch to the build directory
cd ${BUILD}
#This is all of our includes
ALLINCS="-I${BLASINC} -I${LAPACKINC} -I${PYTHONINC}"
ALLLIBS="${BLASLIB} -L${PYTHONLIB}"
#Set our python environment variable
export PYTHON="${PYTHONEXE}"
#Run the generated configure file with our choosen options
#Note "\" characters allow bash commands to be split across lines 
#for easier reading
#Last line is the recommended Psi4 optimization flags
../configure.cmake --prefix="${PSIPREFIX}" \
             --with-cc="${CCOMP}" \
             --with-cxx="${CPPCOMP}" \
             --with-f77="${FORTCOMP}" \
             --with-boost-incdir="${BOOSTINC}" \
             --with-boost-libdir="${BOOSTLIB}" \
             --with-lapack="${LAPACKLIB}" \
             --with-cxxflags="${ALLINCS}" \
             --with-ldflags="${ALLLIBS}" \
             --with-python="${PYTHONEXE}" \
             --with-opt
#Of course configuration will go off without a hitch so we now
#go ahead and make, make install (-j N means using N processors FYI)
make -j 6
make -j 6 install
```

<a name="CMAKEIssues"/>
#### Known bugs and work arounds
[Return to top](#Top)

With the new requirement of boost::mpi (if and only if you have mpi) a sort of data-race can occur while compiling.  Essentially, on enough threads, compiling Psi4 takes less time than compiling boost, causing the linking of Psi4 to crash when it tries to find boost.  The solution is simple, wait for boost to finish compiling (by default all threads finish what they are doing, when one aborts.  So the thread compiling boost will finish when the one linking crashes) then restart the compilation.  Because all of the objects have been made, all that remains is linking, which shouldn't take more than a couple of seconds.  


<a name="Troubleshooting"/>
##Troubleshooting
[Return to top](#Top)

<a name="UndRef"/>
### Undefined References
[Return to top](#Top)

Unfortunately one of the "wonderful" things about supporting two builds is that people usually only worry about using one or the other.  This means if I add some great feature and only make sure Psi4 compiles with this great feature under GNU make, I have very likely broken the cmake build, and vice versa.  Both builds need to know about new directories and source files and failing to tell them about these changes breaks them (Depending on the code in the various CMakeLists.txt and Makefile.in files they may be tolerant off this to an extent).  The point being as code is developed, it is increasingly common that the build systems will break.  In fact at the time of this writing, the cmake build had been broken.

Typically such breaks will manifest as undefined references at linking.  If you get such a problem locate the source code file that contains the reference.  Then add it to the appropriate file.  To do this, lets say `src/lib/libunicorn/libunicorn.cc` now contains an undefined reference to void `shootrainbows()`, which is contained in file `unicorn.cc`.  If the build is not finding the `libunicorn` directory then make sure `src/lib/CMakeLists.txt` contains:

```cmake
add_subdirectory(libunicorn)
``` 

and `src/lib/Makefile.in` contains:

```make
subdirs = libint \
                  libderiv \
      <lots of other libraries that already exist>
          libunicorn
```

then in `src/lib/libunicorn/CMakeLists.txt` find the line that looks like:

```cmake
set(SRC sourcefile1.cc sourcefile2.cc ...)
```

and add `unicorn.cc` to it.  In `src/lib/libunicorn/Makefile.in` check for a line like:

```make
TRUECXXSRC = $(notdir $(wildcard $(srcdir)/*.cc))
```

if you find this line you are good because it is a wildcard matching pattern that automatically adds all source files with extension ".cc".  If instead there is a list of source files, like:

```make
TRUECXXSRC = pony.cc cuddle.cc <other source files>
```

simply add `unicorn.cc` to the list.

<a name="GenAdv"/>
###General debugging advice
[Return to top](#Top)

Detailed errors caused by autoconf's `configure` will appear in `${BUILDDIR}/config.log`.  This file is long as it prints out all sorts of debugging information.  I suggest you start from the bottom and search backwards for "error", `?error` in vi. The cmake configure is usually a lot more explicit about what your error is. 

<a name="CMAKEisbetter"/>
##How to do stuff you did with GMAKE with CMAKE
<a name="plugins"/>
###Building and using plugins
[Return to top](#Top) 

To make a plugin after compiling Psi4 with the "--with-plugins" flag (on by default) go to the plugins directory and type (assuming the Psi4 executable is in your path):

```bash
psi --new-plugin <plugin-name> <optional-plugin-template>
```
****
Important::Make sure you give your plugin a descriptive name, as bland names like: test, plugin, etc. may cause conflicts with existing targets (in the previous two cases the target for launching the entire test set, and the one for building the library that will control your plugin).
***

You will now have to rerun `configure.cmake`, but don't worry it will be fast, it just builds your initial plugin and links it into Psi4.  Now in the directory Psi4 created for your plugin you can modify the source files, add more (make sure to update the CMakeLists.txt file), or do whatever.  Once you are done simply run:

```bash
make <plugin-name>
```

in the build directory, obviously substituting your plugin name in for the angle brackets.  Psi should just now run (assuming you don't change any of the inter-facial code...).

<a name="tests"/>
###Running tests
[Return to top](#Top) 

For the most part nothing has changed with respect to how the test suite is run.  There are four test options: "quicktests", "tests", "longtests", and "test".  The last target is defined by default by CMake and corresponds to the union of the three previous targets.  "quicktests" is the target I suspect most people have run in the past.  "tests" is "quicktests" plus some other tests.  And "longtests" runs a handful of tests deemed too long to run as part of "tests"; however, in my experience they are not horrendously long, so specifying "test" instead of "tests" isn't a big deal.  In the build directory type

```bash
make <test-set-you-want-to-run>
```

currently only the "test" target can be run in parallel.  This is done by:

```bash
make test ARGS=-j6
```

where 6 should be substituted for whatever number of processors you prefer to use.
