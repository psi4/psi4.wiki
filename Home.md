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

Information for Developers
--------------------------
[Psi4 Development Wiki](DevelHome)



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