## Working on branches different than master
Let's say you want to work on the 2.1.x branch from remotes. By default, after you clone this repo, your local repo does not have a branch for 2.1.x therefore if you try to do something like:
`git checkout remotes/2.1.x`
you'll end up having a local repository with no name and that is in detached HEAD state.

The proper way to switch to a branch that is not master is as follows:
1. create a local branch with a proper name, e.g. 2.1.x
2. have the local branch track the remote one

We can achieve this with a single command

`git branch -b 2.1.x origin/2.1.x`