Welcome to the javascript wiki!


```
git remote -v
git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git
git fetch upstream
#Fetch the branches and their respective commits from the upstream repository. Commits to ```master``` will be stored in a local branch, ```upstream/master```.
git checkout master
git merge upstream/master



git reset --hard <commit_id>
git push origin HEAD --force

```