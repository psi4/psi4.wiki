![Psi4 logo](https://github.com/psi4/psi4public/raw/master/media/logos/psi4banner_half_tight.png)

This wiki documents the build process for Psi4 and also serves as a developers' notes and resources page. All other topics and links of interest are to be found at [Psi4 Resource Pages](https://github.com/psi4/psi4public/blob/master/README.rst).

Acquiring, Configuring, Compiling, Testing, and Installing Psi4
---------------------------------------------------------------
 
0. [How to get ahold of Psi](1_Obtaining#find-the-code-quiz)
   0. [How to interact with a conda binary](1_Obtaining#conda-binary)
   0. [How to interact with a source tarball](1_Obtaining#tarball-from-public-github-repository)
   0. [How to interact with a source repository](1_Obtaining#clone-from-public-github-repository)
   0. [How to interact with a source fork](1_Obtaining#fork-from-public-github-repository)
   0. [How to interact with a private source fork](1_Obtaining#fork-from-private-mirror-github-repository)
   0. [How to interact with Psi3](1_Obtaining#psi3-from-sourceforge)

---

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

0. [How to install elsewhere than ``/usr/local/psi4``]
0. [How to configure code to use high angular momentum basis sets]
0. [How to see what build configuration options are available]
0. [How to set CMake and Preprocessor options through the ``setup`` script]
0. [How to compile for debugging]
0. [How to compile elsewhere than ``$top-level-psi4-dir/objdir``]
0. [How to fix error ``RuntimeError: value for ERI``]

sldkjsklfjdl
------------



0. [sldkjsklfjdl][]

Or leave it empty and use the [link text itself]

Some text to show that the reference links can follow later.

[arbitrary case-insensitive reference text]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com

[How to switch ``origin`` between git remotes (ordinary git info)]: zArchive_GitObtaining#obtaining-psi4-from-github

0. sldkfjls [How to switch ``origin`` between git remotes (ordinary git info)] sldkjls

---
Maintaining the Repository
--------------------------

0. [How to switch ``origin`` between git remotes (ordinary git info)](zArchive_GitObtaining#obtaining-psi4-from-github)
* [How to get and use the conda ``Psi4dependencies`` package](zArchive_Conda#getting-and-using-the-psi4dependencies-package)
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