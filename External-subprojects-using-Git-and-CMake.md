Git offers the possibility of splitting one project into many subprojects, each living in its own repository and undergoing development separately. The superproject tracks a __single commit__ (not a branch!) for each of the subprojects. Whenever a subproject is updated, the superproject maintainer can decide to update it or not. [Here](https://chrisjean.com/2009/04/20/git-submodules-adding-using-removing-and-updating/) you can find a nice tutorial on submodules.

This gives a lot of flexibility, e.g. when developing a new interface with an external library. It is especially convenient when coupled to the external project module of CMake.

## Adding submodules as CMake external projects



## Removing submodules

Removing a submodule requires following the steps outlined [here](http://stackoverflow.com/a/1260982)