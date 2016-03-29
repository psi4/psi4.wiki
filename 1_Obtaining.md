###<a name="obtainpsi4"></a>How to obtain Psi4: start with find-the-code quiz, end in ``$top-level-psi4-dir``

Take a **[quiz](1_Obtaining#quiz)** to find the best version of the codebase for your needs, be it binary, tarball, or version-controlled repository. Or, select outright among:

0. [Conda Binary](#condabinary)
0. [Clone from Public GitHub Repository](#clonepsi4public) (_read-only_ unless core developer)
0. [Tarball from Public GitHub Repository](#tarballpsi4public)
0. [Fork from Public GitHub Repository](#forkpsi4public)
0. [Fork from Private Mirror GitHub Repository](#forkpsi4private) (with permission)
0. [Clone from Private Mirror GitHub Repository](#clonepsi4private) (core developers only)
0. [Psi3 from SourceForge](#psi3sourceforge)

---
### <a name="quiz"></a>Find-the-code Quiz

* I just want to run the code. I may tweak the Python, but I’m not developing anything to contribute back to the code base.

  * Provided I still get good, threaded BLAS/LAPACK, I’m willing to sacrifice processor architecture tuning to avoid compiling it myself.

    * I'm on Linux. [Goto Binary](#condabinary)

    * I'm on Mac. Binary forthcoming as soon as I get a chance to work on it. Meanwhile, [Goto ???](#???)

  * I want to compile it myself for best performance on my computer.

    * I'm willing to have minimal dealings with git (e.g., commands ``git clone`` and ``git pull``) in return for easy access in future to new features and bug fixes. [Goto Clone-from-GitHub](#clonepsi4public)

    * I don't want to deal with this newfangled git, just give me a tarball of the source code [Goto Tarball-from-GitHub](#tarballpsi4public)

* I want to run *and* develop in Psi4.

  * In keeping with the open-source philosophy, I don't mind my code being as public as Psi4 itself during the development process. [Goto Fork-from-GitHub](#forkpsi4public)

  * I have scientific competitors, and I don't want to get scooped. [Goto Fork-from-GitHub-Private](#forkpsi4private)

  * *something about plugins*

* I really like parentheses and/or DBOC, so I want Psi3. [Goto Psi3-from-SourceForge](#psi3sourceforge).

* I am a core Psi4 developer, yet I'm still taking this quiz.

  * I have minions whose Psi4 development work I want to supervise through this repository instance. Preferably, [Goto Fork-from-GitHub](#forkpsi4public); otherwise [Goto Fork-from-GitHub-Private](#forkpsi4private)

  * Just give me a repository to commit to directly. Preferably, [Goto Clone-from-GitHub](#clonepsi4public); otherwise [Goto Clone-from-GitHub-Private](#clonepsi4private)


---
### <a name="condabinary"></a>Conda Binary

* ##### Get Initially

  Follow [instructions](http://sirius.chem.vt.edu/psi4manual/master/conda.html#quick-installation) for download and installation of both conda and Psi4. Key command as follows.

  ```bash
>>> conda install -c https://conda.anaconda.org/psi4 psi4
  ```

* ##### Build

  Not applicable as binary is pre-built.

* ##### Get Updates

  ```bash
>>> conda update psi4
  ```

* ##### Contribute Back

  Not applicable as not under git control.


---
### <a name="clonepsi4public"></a>Clone from Public GitHub Repository

* ##### Get Initially

  The Psi4 repository at https://github.com/psi4/psi4 works like [every other GitHub repo](https://help.github.com/articles/which-remote-url-should-i-use/). Locally, clone as below.

  ```bash
# use https or ssh
>>> git clone --recursive https://github.com/psi4/psi4.git
>>> cd psi4
# this is your $top-level-psi4-dir
  ```

* ##### [Build](3_Building)

* ##### Get Updates

  ```bash
# on branch master
>>> git pull origin master
  ```

* ##### Contribute Back

  Not applicable _unless core developer, in which case:_

  ```bash
# on branch master
>>> git pull origin master
>>> git push origin master
  ```


---
### <a name="clonepsi4private"></a>Clone from Private Mirror GitHub Repository

* ##### Get Initially

  The Psi4 repository at https://github.com/psi4/psi4private works like [every other GitHub repo](https://help.github.com/articles/which-remote-url-should-i-use/). Locally, clone as below.

  ```bash
# use https or ssh
>>> git clone --recursive https://github.com/psi4/psi4private.git
>>> cd psi4private
# this is your $top-level-psi4-dir
  ```

* ##### [Build](3_Building)

* ##### Get Updates

  ```bash
# on branch master
>>> git pull origin master
  ```

* ##### Contribute Back

  Core developers can store private branches at will. Commits to master are eligible for publishing on the public repository.

  ```bash
# on branch master
>>> git pull origin master
>>> git push origin master
  ```


---
### <a name="forkpsi4public"></a>Fork from Public GitHub Repository

* ##### Get Initially
  Go to https://github.com/psi4/psi4, and hit the [Fork](https://help.github.com/articles/fork-a-repo/) button to store a Psi4 repository in your GitHub account. Locally, proceed to clone:

  ```bash
# replace johndoe
# use https or ssh
>>> git clone --recursive https://github.com/johndoe/psi4.git
>>> cd psi4
# this is your $top-level-psi4-dir
  ```

  [Set up a connection](https://help.github.com/articles/configuring-a-remote-for-a-fork/) between your forked repository and the parent repository.

  ```bash
>>> git remote add upstream https://github.com/psi4/psi4.git
  ```

* ##### [Build](3_Building)

* ##### Get Updates

  Locally, [update your fork](https://help.github.com/articles/syncing-a-fork/) from the parent repository and store on GitHub at your fork.

  ```bash
# on branch master
>>> git pull origin master
>>> git fetch upstream
>>> git merge upstream/master
>>> git push origin master
  ```

* ##### Contribute Back

  Consider [preparing your contribution in a branch](http://blog.jasonmeridth.com/posts/do-not-issue-pull-requests-from-your-master-branch/) then issue a [GitHub pull request](https://help.github.com/articles/creating-a-pull-request/). Psi4 [contributions](https://github.com/psi4/psi4/blob/master/CONTRIBUTING.md) process.

---

### <a name="forkpsi4private"></a>Fork from Private Mirror GitHub Repository

* ##### Get Initially

  E-mail a [Professor-in-charge](http://psicode.org/developers.php) with your situation and your GitHub username to arrange collaborator access to the private GitHub repository. After you've received e-mail from GitHub notifying you've been added to the repo and *are logged in to GitHub*, https://github.com/psi4/psi4private should be accessible. Hit the [Fork](https://help.github.com/articles/fork-a-repo/) button to store a non-public Psi4 repository in your GitHub account without associated fees. Locally, proceed to clone:

  ```bash
# replace johndoe
# use https or ssh
>>> git clone --recursive https://github.com/johndoe/psi4private.git
>>> cd psi4private
# this is your top-level-psi4-dir
  ```

  [Set up a connection](https://help.github.com/articles/configuring-a-remote-for-a-fork/) between your forked repository and the parent repository.

  ```bash
>>> git remote add upstream https://github.com/psi4/psi4private.git
  ```

* ##### [Build](3_Building)

* ##### Get Updates

  Locally, [update your fork](https://help.github.com/articles/syncing-a-fork/) from the parent repository and store on GitHub at your fork.

  ```bash
# on branch master
>>> git pull origin master
>>> git fetch upstream
>>> git merge upstream/master
>>> git push origin master
  ```

* ##### Contribute Back

  Consider [preparing your contribution in a branch](http://blog.jasonmeridth.com/posts/do-not-issue-pull-requests-from-your-master-branch/) then issue a [GitHub pull request](https://help.github.com/articles/creating-a-pull-request/)


---
### <a name="tarballpsi4public"></a>Tarball from Public GitHub Repository

* ##### Get Initially

  From the Psi4 repository at https://github.com/psi4/psi4, hit the "Download ZIP" button. Locally, unpack as below.

  ```bash
>>> unzip psi4-master.zip
# leave the zip file here during build for version info
>>> cd psi4-master
# this is your $top-level-psi4-dir
  ```

* ##### [Build](3_Building)

* ##### Get Updates

  Download new tarball and rebuild.

* ##### Contribute Back

  Not applicable as source not under git control.


---
### <a name="Psi3-from-SourceForge"></a>Psi3 from SourceForge

* ##### Get Initially

  A tarball of the most recent version of Psi3 (3.4.0 circa 2009) is available from [SourceForge](http://sourceforge.net/projects/psicode/files/psi/3.4.0/)

* ##### Build

  Follow the  ``INSTALL`` file that comes with the distribution. An old computer is probably handy for generating a working executable.

* ##### Get Updates

  Updates are not forthcoming.

* ##### Contribute Back

  This code is not under any development.


<!--
---
### <a name="dummy"></a>Dummy

* ##### Get Initially

  TODO

* ##### Build

  TODO

* ##### Get Updates

  TODO

* ##### Contribute Back

  TODO

-->