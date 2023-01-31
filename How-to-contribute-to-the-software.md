This project is a community work. The programs are [Libre Software](https://www.gnu.org/philosophy/free-sw.en.html) and developed using an open process.

# Contributing code
* `git clone https://github.com/<your username>/clynbu`
* `git checkout -b <branch name>`
* Build
* Read guidelines
* During development remember to update your branch often (say, maybe weekly, or each time you code if you do it less often than weekly)
* Push your changes to your online repo
* Make a pull request

## Updating your remote branch
You can go on GitHub and press 'Sync fork'. This does `git pull --rebase`.

## Avoiding merge commits on branches when updating branches
If you changed anything, and you merge from a remote branch that also has changes, git will grab all the commits create a commit for this merge. When you do this for long lived branches such as the master branch, this is good. ; when done on your temporal 

a remote branch you're fetch When you do fetch & merge on the master branch, git will make a commit just for that update

If you do a git pull, by default it's the same as git fetch + git merge, but can be set to be git fetch + git rebase instead.
 
This is in bootstrapping stages, so this page is pretty empty :)