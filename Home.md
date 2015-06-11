![Psi4 logo](https://github.com/psi4/psi4public/raw/master/media/logos/psi4banner_half_tight.png)

This wiki documents the build process for Psi4 and also serves as a developers' notes and resources page. All other topics and links of interest are to be found at [Psi4 Resource Pages](https://github.com/psi4/psi4public/blob/master/README.rst).

Acquiring, Configuring, Compiling, Testing, and Installing Psi4
---------------------------------------------------------------
 
0. [How to get ahold of Psi](1_Obtaining#quiz)
   0. [How to interact with a conda binary](1_Obtaining#condabinary)
   0. [How to interact with a source tarball](1_Obtaining#tarballpsi4public)
   0. [How to interact with a source repository](1_Obtaining#clonepsi4public)
   0. [How to interact with a source fork](1_Obtaining#forkpsi4public)
   0. [How to interact with a private source fork](1_Obtaining#forkpsi4private)
   0. [How to interact with a private source repository](1_Obtaining#clonepsi4private)
   0. [How to interact with Psi3](1_Obtaining#psi3sourceforge)
0. [What are the requirements for building Psi4](2_Planning#coredepend)
0. [How to build Psi4](3_Building#builddetailed)
0. [Frequently-Asked Questions](4_BuildFAQ)

---
FAQ
---
0. [How to see ``ctest`` testing errors](4_Testing#testsoutput)
0. [How to run a subset of tests](4_Testing#subsettests)
0. [How to run a minute's worth of tests](4_Testing#minutetests)
0. [How to build and install Psi4, the compact version](3_Building#buildquick)
0. [How to build, test, and install Psi4, in detail](3_Building#builddetailed)
0. [How to set up a profiling build](2_Planning#profiling)
0. [What Fortran compilers are approved](9_Fortran#approvedfc)
0. [How to set Fortran compiler flags for the whole project and plugins](9_Fortran#fortranflags)
0. [What C and C++ compilers are approved](9_CXX#approvedcxx)
0. [How to set C and C++ compiler flags for the whole project and plugins](9_CXX#cxxflags)
0. [What are the requirements for pre-built Boost libraries](9_Boost#prebuiltboost)
0. [What are known contraindicated Intel MKL versions](9_BlasLapack#badmkl)
0. [What are known contraindicated Intel ``icpc`` versions](9_CXX#badicpc)
0. [What is the Python 3 status of Psi4](9_Python#python3)
0. [How to obtain Psi4: start with find-the-code quiz, end in ``$top-level-psi4-dir``](1_Obtaining#obtainpsi4)
0. [How to use ``setup`` to configure Psi4 and invoke CMake](2_Planning#cmakeviasetup)
0. [What are the tools and dependencies strictly required for building Psi4](2_Planning#coredepend)
0. [What are the add-on capabilities for Psi4 and what are their dependencies](2_Planning#addondepend)
0. [How to set ``$PSIDATADIR`` and why](2_Planning#psidatadir)
0. [How to run installed Psi4](2_Planning#runfromprefix)
0. [How to run Psi4 from the compilation directory](2_Planning#runfromobjdir)
0. [How to get and use the conda ``Psi4dependencies`` package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)
0. [How to obtain a Fortran compiler for Mac without Fink, MacPorts, or Homebrew](9_Fortran#macgfortran)
0. [How to obtain C and C++ compilers for Mac without Fink, MacPorts, or Homebrew](9_CXX#macxcode)
0. [How to choose the compilation directory, ``$objdir``](2_Planning#chooseobjdir)
0. [How to save configuration settings for a future compilation](2_Planning#doconfigure)
0. [How to see the actual compiling commands (or errors) with ``cmake``](0_FAQ#cmakeverbose)
0. [How to get ``vi`` to highlight git's merge conflict syntax](0_FAQ#vigitmerge)
0. [How to see what ``setup`` and ``cmake`` commands are active for the object directory](0_FAQ#setupobjdir)
0. [How to change the scratch location for compiling LibInt and LibDeriv](0_FAQ#libintscratch)
0. [How to get ``cmake`` on a Mac](0_FAQ#getcmakemac)
0. [How to install elsewhere than ``/usr/local/psi4``](2_Planning#setupprefix)
0. [How to configure code to use high angular momentum basis sets](2_Planning#setupmaxameri)
0. [How to see what build configuration options are available](2_Planning#setuphelp)
0. [How to set CMake and Preprocessor options through the ``setup`` script](2_Planning#setupd)
0. [How to compile for debugging](2_Planning#setuptype)
0. [How to compile elsewhere than ``$top-level-psi4-dir/objdir``](2_Planning#setupobjdir)
0. [How to fix error ``RuntimeError: value for ERI``](2_Planning#erroreriam)


---
Maintaining the Repository
--------------------------

0. [How to switch ``origin`` between git remotes (ordinary git info)](zArchive_GitObtaining#obtaining-psi4-from-github)
* [Long one-page introduction to ``git``(ordinary git info)](zArchive_GitTutorialLong)
* [How to set up ``conda`` to build a Psi4 binary](zArchive_Conda#building-the-binary)
* [How to ``cherry-pick`` a commit from master into a branch (ordinary git info)](zArchive_GitBranches#remote-branches)
* [How to use ``reflog`` and ``rebase --interactive`` to revive a long-lived branch](zArchive_GitBranches#tangled-rebasing)
* [How to connect a local repository to both public and private ``remote`` GitHub repositories](zArchive_GitPublicAndPrivate#setting-up-access-to-both-public-and-private-repositories)
* [How to synchronize the public and private GitHub repositories](zArchive_GitPublicAndPrivate#synchronizing-the-repositories)
* [How to increment release number in code and docs (GnuMake)](zArchive_GitTarball#increment-the-code)
* [How to create a tarball ``archive`` from a branch](zArchive_GitTarball#creating-a-tarball-file-from-a-branch)
* [How to create a flat public GitHub mirror from a branch](zArchive_GitTarball#creating-a-flat-public-github-mirror-from-a-branch)
* [How to understand why git is the way it is: the Git Parable](http://tom.preston-werner.com/2009/05/19/the-git-parable.html)

---
<a name="labnotes"></a> LAB, 7 Jun 2015] Notes on revamped Wiki
---------------------------------------------------------------

* write FAQ rather than paragraph where possible
  * put question in-line with narrative if appropriate (like the 9_*) pages, otherwise put question at end of 0_FAQ or 2_Planning, or whereever
  * copy link to *all* questions to Home page
  * where appropriate to narrative, copy link to question as bullet point
* zArchive pages have been harvested into FAQ
* non-numbered, non-zArchive papers haven't been dealt with yet

---
Un-revamped Pages
-----------------

* [[How to Obtain the Code from GitHub|GitObtainingNew]] -- Checking out the code from the Git repository (for new developers -- github only)
* [[Git Tutorial|GitTutorial]] -- Quick tutorial for Git
* [[Obsolete GitHub/Sirius Instructions|GitObtaining]] -- Checking out the code from the Git repository (for longtime developers -- sirius & github era)
* [[Building with cmake|CmakeFAQ]] -- Frequently encountered problems with solutions
* [[LibDIIS]] -- DIIS extrapolation class
* [[LibMints]] -- Integral generation class
* [[Test Cases|TestSuite]] -- The Psi4 test suite
* [[Orbital Dimensions|OrbitalDimensions]] -- The conventions used within the code when referring to the basis set size in different representations
* [[Best Practices|BestPractices]] -- Things you should keep in mind when writing PSI4 code
* [[BLAS and LAPACK|BLASandLAPACK]] -- How to properly call BLAS1-3 and LAPACK
* [[QT Creator and Psi|QtCreatorAndPsi]] -- How (and why) to use the Qt Creator IDE for PSI4 development
* `The C++0x FAQ <http://www.stroustrup.com>`_
* [The Biggest Changes in C++11](http://blog.smartbear.com/c-plus-plus/the-biggest-changes-in-c11-and-why-you-should-care/)
* [autoconf](www.freesoftwaremagazine.com/articles/configuring_a_project_with_autoconf) -- A readable chapter on autoconf, config.status, Makefile.in etc. that is largely consistent with psi4's make system