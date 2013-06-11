Dummy
=====

Obtaining Psi4 from Github
--------------------------

Psi4 is hosted as a private repository on GitHub. Therefore the first step to accessing the code is to create a GitHub account and to ask one of the primary developers to add you as a collaborator. (If you've committed substantially to Psi4 already, make sure the e-mail address with which you committed to sirius is associated (needn't be primary) with your GitHub account.) After you've received e-mail from GitHub notifying you've been added to the repo and are *logged in to GitHub*, try one of the SSH or HTTP routes below, followed by the General section.

SSH
### 

Before you can check out a copy of PSI from Github, you must ensure that your SSH key from the machine you wish to check out PSI to has been registered with your account on Github.  Go to account settings, select SSH keys, and paste the SSH key (from $HOME/.ssh/id_rsa.pub) from the machine you're using. (If you don't have this file, run ``ssh-keygen`` and accept the defaults to create the needed file.)
 
To check out a fresh working copy of the repository (if you get a 401 error, check your ``git --version``. It needs to be at least 1.7.10)::

  git clone git@github.com:psi4/psi4.git

If during the first clone or pull operation, you get ::
    
    Permission denied (publickey).
    fatal: The remote end hung up unexpectedly

you will need to generate and/or add a public key to github. See the following for details: https://help.github.com/articles/generating-ssh-keys

HTTP
####

Alternately, you can use the http interface to github, which avoids dealing with SSH keys and instead uses your username and password for each interaction. To avoid retyping your password, follow the instructions on password caching at https://help.github.com/articles/set-up-git#password-caching . 

To check out a fresh working copy of the repository (if you get a 401 error, check your ``git --version``. It needs to be at least 1.7.10)::

  git clone https://github.com/psi4/psi4.git

General
#######

If you haven't used git on this computer before, it's worthwhile to set a couple configure lines so you'll appear in the statistics. (``git config --list`` to see what's already set)::

   git config --global user.name "Your Name Here"
   git config --global user.email "your_email@example.com"

Now you can compile psi as usual. Instructions at http://sirius.chem.vt.edu/psi4manual/master/installfile.html .

To update your current copy to include the latest commits::

  git pull origin master

In this command ``origin`` is a remote identifier that refers to where the repository came from, in this case sirius. ``master`` refers to the branch from sirius you want to pull from. Issuing a git pull command will fetch and merge the requested branch into your current branch.

To check in code to the ``master`` branch (substitute branch name if not on ``master``), make the commit locally (git's ``add`` and ``commit`` commands), then execute the following commands. If there are conflicts after the ``pull`` command, you'll need to resolve them, ``add`` and ``commit`` the resolved files, then try the ``pull`` and ``push`` commands below again. ::

    >>> git pull origin master
    >>> git push origin master

Remote Branches
---------------

Occasionally, we take a snapshot of the code for a release, while development continues on the master branch. However, we might discover a bug that needs to be fixed in both the master branch and the snapshots. To find out which branches exist in the repository, you can ask git::

    git branch -r

Assume we've taken a snapshot called `4.0b1`; there is a commit on the master branch that we want to apply to this release too. The first thing is to get onto the 4.0b1 branch. With newer (circa 1.7.3) versions of Git, you can just run (on a clean branch)::

    git checkout origin 4.0b1

with older versions of Git, this will give an error: "error: pathspec '4.0b1' did not match any file(s) known to git." If this happens, you can use the alternative syntax::

    git checkout -b 4.0b1 origin/4.0b1

The latter will create a new local branch called `4.0b1` and pull the latest 4.0b1 version in from the main repository. Whichever mechanism you use, you should now be on a 4.0b1 branch. Now we want to find the SHA number for the commit on the master branch that we want to apply. Only the first few digits of the commit SHA are required (enough to make it unique among all commits in the repo). The best source for the SHA number for the commit is the GitHub Code/Commits tab (the first few digits of the SHA are shown next to every commit). Looking at the timeline, we find that the SHA for the commit we want to apply (from the master branch) is `8d4854`. To apply that to the curent branch, we run::

    git cherry-pick 8d4854

Now we can simply run the tests, and push the patch back into the repository's 4.0b1 branch::

    git push origin 4.0b1

Local Branches
--------------

The preferred practice is to leave your master branch to only reflect the current state of the repository on GitHub. That being said, all your local development should reside on a different branch. This branch can reside locally only or can be backed-up to GitHub with `git push origin greatcode` and `git pull origin greatcode`. Periodically (if your branch is long-lived) or when you are ready to check in changes, your code will need to be merged into the master branch.

Creating a branch
+++++++++++++++++

There are two ways of creating and checking out a new local branch. If a remote branch you want isn't available, you may need to `git pull` just this once instead of `git pull origin master`. ::

    git branch greatcode
    git checkout greatcode

or ::

    git checkout -b greatcode

Listing local branches
++++++++++++++++++++++

This lists all the local branches in the current source tree. The branch with the * indicates the current branch.::

    % git branch
      2ndderiv
      cdsalcs
      configure
      dmatrix
      f12
    * master
      strategy

Switching branches
++++++++++++++++++

In this example I'm switching to the cdsalcs branch in the list above. ::

    git checkout cdsalcs

Deleting branches
+++++++++++++++++

Be careful that you do not delete a branch you need! ::

    git branch -d cdsalcs

If the branch you want to delete is not fully merged into either its parent branch, git will complain. To force git to delete the branch::

    git branch -D cdsalcs

Merging (Rebasing) Branches
---------------------------

So you're ready to merge in your `greatcode` branch into the `master` branch. First make sure `master` is up-to-date, then move to the `greatcode` branch::

    git checkout master
    git pull origin master
    git checkout greatcode

Next, make quite sure you're on the `greatcode` branch::

    % git status
    # On branch greatcode
    nothing to commit (working directory clean)

Ensure greatcode has any and all new updates from the master branch::

    % git rebase master

Resolve any conflicts and compile the code to make sure no bugs have been introduced.

Switch to the master branch and merge `greatcode` into it. ::

    % git checkout master
    % git merge greatcode

The master branch now contains greatcode.

Tangled Rebasing
----------------

When `greatcode` is significantly behind and ahead of `master` (long left and right lines in https://github.com/psi4/psi4/branches) or people have made mistakes in checking in code, rebasing may not be straightforward. Here's a few commands that can help.

If you do a rebase (within a branch or from `master`), and you want to discard the whole thing, examine reflog::

    % git reflog --all
    0012758 refs/heads/efp@{0}: commit: Add back changes that got lost in the rebase and slight tweaks for proper running.
    6001c28 refs/heads/efp@{1}: rebase finished: refs/heads/efp onto 6d40a1c06fc5af6f4e983ac8d95b28121a2b78b1
    0d45649 refs/heads/efp@{2}: commit: Repeat commit of libefp interface that had been lost in merge commit
    b4b25c4 refs/heads/efp@{3}: reset: moving to b4b25c4
    89ae8fc refs/heads/efp@{4}: rebase -i (finish): refs/heads/efp onto 6a145ef
    b4b25c4 refs/heads/efp@{5}: rebase -i (finish): refs/heads/efp onto 6a145ef
    d096b42 refs/heads/efp@{6}: branch: Created from refs/remotes/origin/efp

The above shows an interactive rebase of the efp branch that's good (`b4b25c4`), followed by one that's bad (`89ac8fc`), so we reset the code base to the end of the good changeset::

    git reset --hard b4b25c4

There's a commit atop the good changeset (`0d45649`), then a final (non-interactive) `git rebase master` that finishes at `6001c28`, and a last commit (`0012758`). For a within-branch rebase that you want to make sure didn't alter the final state of the code, reflog's useful again. For example, to make sure after rebase `b4b25c4` above that code wasn't lost, one could run the following and hope for a clean output::

    git diff HEAD d096b42

One reason why the above might not have given a clean output is if someone pulled, was prompted to resolved conflicts and make a merge commit, did resolve those conflicts but didn't commit, added good new code, and committed, still as a merge commit. Rebasing ignores merge commits so that good code would be lost when the branch is rebased to master. A strategy to find and correct such problems internally within the branch before involving `master` is to find out how many commits are unique to the `greatcode` branch.

One way to find how many `greatcode` commits are going to replay on top of `master` is by::

    git merge-base greatcode master

    % git merge-base efp master
    6d40a1c06fc5af6f4e983ac8d95b28121a2b78b1
    % git show     6d40a1c06fc5af6f4e983ac8d95b28121a2b78b1
    commit 6d40a1c06fc5af6f4e983ac8d95b28121a2b78b1
    Merge: 6db5dae d9eb4dd
    Author: Eugene DePrince <deprince@Eugenes-MacBook-Pro.local>
    Date:   Mon Mar 11 19:46:55 2013 -0400

        Merge branch 'master' of github.com:psi4/psi4

Then do an interactive rebase back that far::

    git rebase -i HEAD~24

Change nothing in the resulting script. This skips all the merge commits, and prompts you to do new conflict resolutions. At the end, diff the current state of the code with the pre-rebase state (the `git diff HEAD d096b42` example above). If there are any changes, apply and re-commit them, before proceeding with `git rebase master`.

The general course of a `git rebase master` is to issue the command, wait for it to stop when it can't apply changesets, run `git status` to see what files are under contention, resolve the conflicts in each file and `git add` or `git rm` file as appropriate. Adding is sufficient, there's no need to commit unless it prompts you with a vi window. Issue `git rebase --continue` and repeat the process until all changesets have been applied. If upon continuing it asks if you forgot to git add and mentions skipping the commit, if `git status` shows nothing to change, it's fine to take the advice and issue `git rebase --skip`.

Since the above shouldn't have been nearly so complicated if you were working on a solo branch, `greatcode` was probably a shared branch, and you had better have warned all your collaborators to check in their code before the whole rebasing process started (in fact, everywhere on the internet you will be advised not to issue the following command because you're rewriting a shared history). Issue the following and advise your collaborators that the branch is open for check-in again, and they should probably re-clone. ::

    git push --force origin greatcode