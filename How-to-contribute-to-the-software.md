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
You can get on GitHub and press 'Sync fork' with the master branch selected. 

## Avoiding merge commits when updating branches
If you changed anything, and you merge from a remote branch that also has changes, git will put all remote changes into a new commit instead of keeping the remote commits and keeping your changes. Likewise, if you do a git pull, by default it's the same as `git fetch` + `git merge`.

Therefore, instead of a merge, either do `git fetch` + `git rebase`, or `git pull --rebase` which is the same. `git fetch` updates the data your repository has about the remote, but does not change your working copy, so `git rebase` is what actually makes the changes.

You may run `git merge --ff-only` which will do a merge if it will not result in a merge commit.

This is enforced by GitHub's branch protection rules

## Maintenance of the master branch

### Backport changes from Synfig
* See [[sync_synfig]]

### Merge your branches into Clynbu's master branch
Typically you'd need to do a pull request for this.

If you have push permissions, and a maintainer is fine with the change, you may add the change directly to the master branch. You can do this with

1. `git checkout -b <branch>`
2. `git rebase master`
3. `git checkout master`
4. `git git merge --ff-only <branch>`
5. `git push <remote> master`

If you don't know what these commands do and why they are suggested, just make a pull request

---
 
This is in bootstrapping stages, so this page is pretty empty :)