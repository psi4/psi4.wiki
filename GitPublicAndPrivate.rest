Setting up Access to Both Public and Private Repositories
---------------------------------------------------------

The public repository is at psi4/psi4public.git.  The private one is at psi4/psi4.git.  We intend for the master branch to stay synchronized between these branches.  The private repository only exists to allow for private branches to be developed before they are ready to be accessible publicly.

Occasionally a developer makes a change on the master branch of one repository (public or private), and the change needs to be propagated into the master branch of the other repository.  This document explains how to do that.

Let's suppose we have a copy of the public repository, checked out using ::

   git clone https://github.com/psi4/psi4public.git psi4

We can set up access to the private repository (assuming the user has been added as a collaborator) using ::

   git remote add priv https://github.com/psi4/psi4.git

Now we can check what repositories we have access to using ::

   git remote -v

This should print back the following: ::

   origin https://github.com/psi4/psi4public.git (fetch)
   origin https://github.com/psi4/psi4public.git (push)
   priv https://github.com/psi4/psi4.git (fetch)
   priv https://github.com/psi4/psi4.git (push)

To make it easier to remember if origin refers to the public or private branches, we can create an alias to the public repository like this ::

   git remote add pub https://github.com/psi4/psi4public.git

Now we can list the repositories with git remote -v and get ::

   origin https://github.com/psi4/psi4public.git (fetch)
   origin https://github.com/psi4/psi4public.git (push)
   priv https://github.com/psi4/psi4.git (fetch)
   priv https://github.com/psi4/psi4.git (push)
   pub https://github.com/psi4/psi4public.git (fetch)
   pub https://github.com/psi4/psi4public.git (push)

Now everything is set up for us to access both repositories.

Synchronizing the Repositories
------------------------------


