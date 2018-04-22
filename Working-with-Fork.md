# Working with a SLAMP fork

When you are working on a new project. You would usually create a git fork of this SLAMP project so you can customise SLAMP for the needs of the specific project.

After you have forked the SLAMP project, there might be some changes made to the original project that you want to include in your forked version. 

You can use git merge, follow these instructions here:

https://help.github.com/articles/merging-an-upstream-repository-into-your-fork/

or you can quickly follow these steps

* change directory to the child fork you want to sync with the original
* checkout the branch you want, eg ````git checkout master````
* ````git pull git@github.com:expertcoder/slamp.git master --no-commit````
* resolve any conflicts
* commit the merge ````git commit -m "merge changes from original fork"````
* ````git push````

### Merge changes in fork back to main fork

If you make changes to a "child" fork and want to put them on the original master fork, you will need to cherry-pick

Try something like

````
#first change directory to the original master repo
git remote add someUser git@github.com:{{forked-repo-path}}.git
git fetch someUser
git cherry-pick -n {commit hash}
````

Related Resources:
* http://stackoverflow.com/questions/1405030/using-git-how-can-i-selectively-pull-merge-changes-from-anothers-fork
