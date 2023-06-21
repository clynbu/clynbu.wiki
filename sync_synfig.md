How to keep this fork up to date

There are at a minimum three branches: upstream, master and working
* Master is what should be used as a base for development, and for releases. Rebase is never done on this branch 
* Upstream is the commit from Synfig that master is currently based on. It can only change by being synchronized with it's origin. It's public so everyone can easily keep track of master's base
* Working is a development branch. It's public so others can see what is being worked on, but others should not base their work on it. It's also used as a middle step to merge the upstream branch into master. Expect the commit history of this branch to be rewritten often, including using git rebase

You are welcome to create your own development branch, and encouraged to make it public and to push often. This way people can avoid working on the same task and can provide feedback early. It can be later merged into the master branch

## Monitoring changes
* To be done once per week
* Commits to be included are selected
1. Sync the remote (online) 'upstream' branch with origin

## Merging from upstream
* Ideally you have a development branch with no uncommited changes (working tree changes) and no staged commits (no files in the index). If you don't, you will have to fix merge conflicts with your stash
* These steps will rewrite master branch public history by adding Synfig's changes before ours, but will not create new commits
1. Pull (fetch and merge) the remote upstream branch into the local one
2. Checkout the master branch locally
3. Hard reset the local master branch to the local upstream branch's tip
4. Merge the local development branch into the local master branch. Fix conflicts manually as needed
5. Unit tests (if there are any) should be run to detect breaking changes. Other kinds of testing may eventually be added
6. Push the local master branch to remote
7. Stash local changes on the development branch
8. Hard reset the local development branch to the master branch's tip 
9. Pop the stash on the development branch. Fix conflicts manually as needed

## Interface documentation
* Ideally this documentation would be from upstream. Alternatively, it should be contributed upstream. If upstream won't maintain the documentation, this project should maintain their own documentation about upstream
* Things to document are interfaces, and unintuitive internal workings
* This should be automated as much as possible
* Manual documentation is to be done whenever code changes

## Updating the main repo
* Planned to be done once per week, with a minimum of two days after change monitoring
* Ideally it should be scripted. Human intervention should be limited to running the script and fixing conflicts

### Patching
Due to the number of changes, fetching and merging is likely to fail, so patches need to be used

* Record the SHA-1 of the last commit applied, together with it's date and time
* `git format-patch <SHA-1 of last commit commit> --full-index` creates a patch for each non-merge commit. '--full-index' uses entire blob object names instead of parts, which can prevent some conflicts
* `git am -3 --signoff < <patch file>` will apply the patch. The '-3' argument performs a three way merge, which can prevent some conflicts. The '--signoff' argument also recording the name of the person who applied the patch in the commit
