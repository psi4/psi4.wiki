## Frequently Asked Questions regarding Obtaining, Compiling, and Testing the code
More FAQ for developers [here](DevelHome)

### Buidling, Configuring, and Installing Psi4
0. [How to obtain Psi4: start with find-the-code quiz, end in ``$top-level-psi4-dir``](1_Obtaining#obtainpsi4)
0. [How to get and use the conda ``Psi4dependencies`` package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)
0. [How to handle "runtime library may be hidden" when building with Anaconda Python](8_FAQ_Contents#libmwcondapy)
0. [How to build and install Psi4, the compact version](3_Building#buildquick)
0. [How to build, test, and install Psi4, in detail](3_Building#builddetailed)
0. [How to see what build configuration options are available](2_Planning#setuphelp)
0. [What are the tools and dependencies strictly required for building Psi4](2_Planning#coredepend)
0. [What GCC fundamental libraries are approved](9_CXX#approvedgcc)
0. [How to choose the compilation directory, ``$objdir``](2_Planning#chooseobjdir)
0. [How to compile elsewhere than ``$top-level-psi4-dir/objdir``](2_Planning#setupobjdir)
0. [How to change the scratch location for compiling LibInt and LibDeriv](8_FAQ_Contents#libintscratch)
0. [How to install elsewhere than ``/usr/local/psi4``](2_Planning#setupprefix)
0. [How to save configuration settings for a future compilation](2_Planning#doconfigure)
0. [How to see the actual compiling commands (or errors) with ``cmake``](8_FAQ_Contents#cmakeverbose)
0. [How to use ``setup`` to configure Psi4 and invoke CMake](2_Planning#cmakeviasetup)
0. [How to see what ``setup`` and ``cmake`` commands are active for the object directory](9_CMake#setup)
0. [How to get ``cmake`` on a Mac](8_FAQ_Contents#getcmakemac)
0. [How to configure code to use high angular momentum basis sets](2_Planning#setupmaxameri)
0. [How to set CMake and Preprocessor options through the ``setup`` script](2_Planning#setupd)
0. [How to build Psi4 as an importable python module / shared object library](8_FAQ_Contents#psi4so)
0. [How to force use of pre-built Boost libraries on Mac](9_Boost#macboostbrew)
0. [How do I set up the scratch directory ?](8_FAQ_Contents#psi4scratch)
0. [How to fix ``plugin needed to handle lto object`` when building CheMPS2](9_CheMPS2#chemps2gccflto)
0. [How to satisfy the GCC >= 4.9 requirement without updating the OS](8_FAQ_Contents#modgcc)
0. [How to fix ``undefined symbol: _Py_FalseStruct``](8_FAQ_Contents#wrongpyfalse)

### Running Psi4
0. [How to fix error ``RuntimeError: value for ERI``](2_Planning#erroreriam)
0. [How to run installed Psi4](2_Planning#runfromprefix)
0. [How to run Psi4 from the compilation directory](2_Planning#runfromobjdir)
0. [How do I retain specific Psi4 scratch files ?](8_FAQ_Contents#psi4fileretention)
0. [How to use Psi4 within a PBS queue ?](8_FAQ_Contents#psi4PBS)
0. [How to fix ``No module named request`` or ``urllib`` on Mac](8_FAQ_Contents#condapymacrequest)
0. [How to fix error ``ImportError: No module named numpy``](9_Numpy#nomodulenumpy)

### Testing 
0. [How to see ``ctest`` testing errors](4_Testing#testsoutput)
0. [How to run a subset of tests](4_Testing#subsettests)
0. [How to run a minute's worth of tests](4_Testing#minutetests)

### Compiler Options
0. [What Fortran compilers are approved](9_Fortran#approvedfc)
0. [How to set Fortran compiler flags for the whole project and plugins](9_Fortran#fortranflags)
0. [How to obtain a Fortran compiler for Mac without Fink, MacPorts, or Homebrew](9_Fortran#macgfortran)
0. [What C and C++ compilers are approved](9_CXX#approvedcxx)
0. [How to set C and C++ compiler flags for the whole project and plugins](9_CXX#cxxflags)
0. [How to obtain C and C++ compilers for Mac without Fink, MacPorts, or Homebrew](9_CXX#macxcode)

### Add-Ons
0. [What are the add-on capabilities for Psi4 and what are their dependencies](2_Planning#addondepend)


### Other FAQ's
0. [How to get and interpret the version number](Versioning#getversion)
0. [What are the requirements for pre-built Boost libraries](9_Boost#prebuiltboost)
0. [What are known contraindicated Intel MKL versions](9_BlasLapack#badmkl)
0. [What are known contraindicated Intel ``icpc`` versions](9_CXX#badicpc)
0. [What is the Python 3 status of Psi4](9_Python#python3)
0. [How to set ``$PSIDATADIR`` and why](2_Planning#psidatadir)