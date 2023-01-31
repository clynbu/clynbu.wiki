This project is a community work. The programs are [Libre Software](https://www.gnu.org/philosophy/free-sw.en.html) and developed using an open process.

# Contributing code
* `git clone https://github.com/<your username>/clynbu`
* `git checkout -b <branch name>`
* Build
* Read guidelines
* During development remember to update your branch often (say, maybe weekly, or each time you code if you do it less often than weekly)
* Push your changes to your online repo
* Make a pull request

## Updating your remote GitHub branch
You can get on GitHub and press 'Sync fork'

## Avoiding merge commits when updating branches
If you changed anything, and you merge from a remote branch that also has changes, git will put all remote changes into a new commit instead of keeping the remote commits and keeping your changes. Likewise, if you do a git pull, by default it's the same as `git fetch` + `git merge`.

Therefore, instead of a merge, either do `git fetch` + `git rebase`, or `git pull --rebase` which is the same. `git fetch` updates the data your repository has about the remote, but does not change your working copy, so `git rebase` is what actually makes the changes.

You may run `git merge --ff-only` which will do a merge if it will not result in a merge commit.

---
 
This is in bootstrapping stages, so this page is pretty empty :)