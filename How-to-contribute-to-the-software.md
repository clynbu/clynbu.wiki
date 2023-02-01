This project is a community work. The programs are [Libre Software](https://www.gnu.org/philosophy/free-sw.en.html) and developed using an open process.

# Contributing code
* `git clone https://github.com/<your username>/clynbu`
* `git checkout -b <branch name>`
* Build
* Read guidelines
* During development remember to update your branch often (say, maybe weekly, or each time you code if you do it less often than weekly)
* Push your changes to your online repo
* Make a pull request

## Updating your remote GitHub master branch
You can get on GitHub and press 'Sync fork' with the master branch selected

Alternatively, if you have push privileges, you may update your local master branch then push

## Avoiding merge commits when updating branches
If you changed anything, and you merge from a remote branch that also has changes, git will put all remote changes into a new commit instead of keeping the remote commits and keeping your changes. Likewise, if you do a git pull, by default it's the same as `git fetch` + `git merge`.

Therefore, instead of a merge, either do `git fetch <remote>/master` + `git rebase`, or `git pull --rebase` which is the same. `git fetch` updates the data your repository has about the remote, but does not change your working copy, so `git rebase` is what actually makes the changes.

You may run `git merge --ff-only` which will do a merge only if it will not result in a merge commit.

This is enforced by GitHub's branch protection rules

## Removing merge commits
On Clynbu's history, merge commits should be avoided but if you already have a merge commit, assuming you want the code changes without the merge commit, decide how to best proceed depending on the situation:

* The merge commit is on Clynbu's remote master branch

Let it be. Everyone makes mistakes, and rewriting public history if you are going to keep the code anyway does more harm than good

* The merge commit is on a remote branch that is not Clynbu's master
This is handled the same way as local branches, except that at the end you'll have to do `git push --force`

* The merge commit is on a local branch
Assuming you have no changes in your working directory, including untracked files, and the merge commit is the last commit:

1. `git checkout -b <branch name>` will switch your local repo to the branch where the merge commit is
2. `git reset --hard <commit before merge>` will set the branch state to before the merge. '--hard' makes sure changes by commits after the selected one are dropped
3. `git clean --force` will erase untracked files. '--force' is required to erase for untracked files, which would be left for files added even after `git reset --hard`
3. `git pull --rebase <remote> master`. This is the normal update procedure. It will fetch and rebase against the master branch. The remote is typically called 'origin'

If you have desired commits after the merge commit, you'll have to use interactive rebase instead

### Notes
* If you have changes in your working directory, you may stash them and pop the stash when you're done
* Do not use `git revert` for this. It will not remove the merge commit, and instead will add another commit to undo the code changes
* Merge commits cannot be squashed

## Editing commit messages
If you made a commit that does not conform to the [[commit_style]] then TODO

## Maintenance of the master branch

### Backport changes from Synfig
* See [[sync_synfig]]

### Merge your branches into Clynbu's master branch
Typically you'd need to do a pull request to merge, after pushing to a remote development fork. After the pull request is merged, you can delete the branch locally and remotely

If you have push permissions to Clynbu's master branch, and a maintainer is fine with the change, you may add the change directly to the master branch. First update your local master branch. Next, one way of doing it is:

1. `git checkout -b <branch>`
2. `git rebase master`
3. `git checkout master`
4. `git merge --ff-only <branch>`
5. `git push <remote> master`
6. `git branch --delete <branch>`
7. `git push <remote> --delete <branch>`

No explanation for these commands is given because it is assumed you know what these do, and why they are suggested

### Fix erroneous commits on Clynbu's master branch

Use `git revert` unless there are legal reasons not to maintain history. If the commit has more than one parent, you'll have to add '-m <parent number>' and if that commit to revert to is not the HEAD you'll also have to specify it

---
 
This is in bootstrapping stages, so this page is pretty empty :)