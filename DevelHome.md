Key Information For Developers
------------------------------
* We have set up a [Developer News and Discussion category](http://forum.psicode.org/c/developer-news) under our [user forum](http://forum.psicode.org).  We will use this instead of a developers' email list.  Go to the category, click "About the Developer News and Discussion category", and select "Watching" to get an email notification of any posts (or "Tracking" if you just want to be emailed when somebody mentions you or replies to you).  To communicate with other developers, do it here.

Frequently Asked Questions
--------------------------
* [How to name keywords in ``src/bin/psi4/read_options.cc`` ](BestPractices#how-to-name-keywords-in-srcbinpsi4read_optionscc)
* [What is the Python 3 status of Psi4](9_Python#python3)
* [How to compile for debugging](2_Planning#setuptype)
* [How to set up a profiling build](2_Planning#profiling)
* [How to get ``vi`` to highlight git's merge conflict syntax](8_FAQ_Contents#vigitmerge)
* [How to see what ``setup`` and ``cmake`` commands are active for the object directory](8_FAQ_Contents#setupobjdir)
* [How to use Valgrind with Psi4](0_FAQ_Contents#valgrindpsi)
* [How to choose CMake variables for a non-vital non-Fortran module](8_FAQ_Contents#cmakevaroptcxx)
* [How to see the current pass/fail status of the test suite](8_FAQ_Contents#WhatJobsPass)
* [How to decide upon and make a version bump](Versioning#bumpminor)
* [How to refer to Psi4](Versioning#writepsi4)



``git`` Information
-------------------
* [How to understand why git is the way it is: the Git Parable](http://tom.preston-werner.com/2009/05/19/the-git-parable.html)
* [A ``git`` tutorial](A-Git-Tutorial)
* [How to switch ``origin`` between git remotes](zArchive_GitObtaining#obtaining-psi4-from-github)
* [How to ``cherry-pick`` a commit from master into a branch](GitCherryPicking)
* [How to use ``reflog`` and ``rebase --interactive`` to revive a long-lived branch](GitTangledRebasing)

Maintaining the Repository
--------------------------
* [How to set up ``conda`` to build a Psi4 binary](zArchive_Conda#building-the-binary)
* [How to connect a local repository to both public and private ``remote`` GitHub repositories](zArchive_GitPublicAndPrivate#setting-up-access-to-both-public-and-private-repositories)
* [How to synchronize the public and private GitHub repositories](zArchive_GitPublicAndPrivate#synchronizing-the-repositories)

Good Info Deprecated for Psi4
-----------------------------
* [How to increment release number in code and docs (GnuMake)](zArchive_GitTarball#increment-the-code)
* [How to create a tarball ``archive`` from a branch](zArchive_GitTarball#creating-a-tarball-file-from-a-branch)
* [How to create a flat public GitHub mirror from a branch](zArchive_GitTarball#creating-a-flat-public-github-mirror-from-a-branch)


Work in Progress
----------------
* [Psi4 1.0 Release To-do list](TODO)

---
<a name="labnotes"></a> LAB, 7 Jun 2015 Notes on revamped Wiki
---------------------------------------------------------------

* write FAQ rather than paragraph where possible
  * put question in-line with narrative if appropriate (like the 9_*) pages, otherwise put question at end of 0_FAQ or 2_Planning, or whereever
  * copy link to *all* questions to Home page
  * where appropriate to narrative, copy link to question as bullet point
* zArchive pages have been harvested into FAQ
* non-numbered, non-zArchive papers haven't been dealt with yet

Un-revamped Pages
-----------------

* [[How to Obtain the Code from GitHub|GitObtainingNew]] -- Checking out the code from the Git repository (for new developers -- github only)
* [[Git Tutorial|GitTutorial]] -- Quick tutorial for Git
* [[Obsolete GitHub/Sirius Instructions|GitObtaining]] -- Checking out the code from the Git repository (for longtime developers -- sirius & github era)
* [[Building with cmake|CmakeFAQ]] -- Frequently encountered problems with solutions
* [[LibDIIS]] -- DIIS extrapolation class
* [[LibTrans]] -- Integral transformation and custom MO space classes
* [[LibMints]] -- Integral generation class
* [[Test Cases|TestSuite]] -- The Psi4 test suite
* [[Orbital Dimensions|OrbitalDimensions]] -- The conventions used within the code when referring to the basis set size in different representations
* [[Best Practices|BestPractices]] -- Things you should keep in mind when writing PSI4 code
* [[BLAS and LAPACK|BLASandLAPACK]] -- How to properly call BLAS1-3 and LAPACK
* [[QT Creator and Psi|QtCreatorAndPsi]] -- How (and why) to use the Qt Creator IDE for PSI4 development
* `The C++0x FAQ <http://www.stroustrup.com>`_
* [The Biggest Changes in C++11](http://blog.smartbear.com/c-plus-plus/the-biggest-changes-in-c11-and-why-you-should-care/)