How to keep this fork up to date

There are at a minimum three branches: upstream, master and working_coz
* Master is what should be used as a base for development, and for releases. History is never rewritten, so there's no rebase, squash or cherry-pick
* Upstream represents the commit from Synfig that master is currently based on. It can only change by being synchronized with origin
* Working_coz is a development branch. It's public so others can see what is being worked on, but others should not base their work on it. Expect the commit history to be rewritten often

You are welcome to create your own development branch(es), and encouraged to make it/them public and to push often. This way people can avoid working on the same task and can provide feedback early. Changes can later be merged into the master branch

## Monitoring changes
* To be done once per two weeks
* Commits to be included are selected
1. Sync (pull) the remote (online) upstream branch with origin

## Updating the master branch from upstream
* Planned to be done once per two weeks, with a minimum of two days after change monitoring

1. Pull (fetch and merge) the remote upstream branch into the local one
2. Pull (fetch and merge) the local upstream branch into the master branch. This will create a merge commit, but it's better than rewriting history. The commit message should be "sync: merge branch 'upstream' up to commit \<seven digit SHA-1 hash>" 
3. Run unit tests (if there are any) to detect breaking changes. Other kinds of testing may eventually be added
4. Fix any issues found by the tests
5. Push local master to remote master
6. If there are any issues with the tests themselves, not the functional code, fix them and commit the fixes to remote

## Updating your local development branch from master
* Ideally your current branch has no uncommited changes (working tree changes) and no staged commits (no files in the index). If you don't, you will have to stash them and fix merge conflicts when you pop the stash

1. Pull the remote master branch into the local master branch
2. Stash local changes on the development branch 
3. Pull --rebase (fetch & rebase) the local master branch into the development branch. Fix conflicts manually as needed
4. Run the available software tests
5. Fix issues found by tests
6. Pop the stash. Fix conflicts manually as needed

## Interface documentation
* Ideally this documentation would be from upstream. Alternatively, it should be contributed upstream. If upstream won't maintain the documentation, this project should maintain their own documentation about upstream
* Things to document are interfaces, and unintuitive internal workings
* This should be automated as much as possible
* Manual documentation is to be done whenever code changes

### Patching
In case fetching and merging fails, patches can be applied

* Record the SHA-1 of the last commit applied, together with it's date and time
* `git format-patch <SHA-1 of last commit commit> --full-index` creates a patch for each non-merge commit. '--full-index' uses entire blob object names instead of parts, which can prevent some conflicts
* `git am -3 --signoff < <patch file>` will apply the patch. The '-3' argument performs a three way merge, which can prevent some conflicts. The '--signoff' argument also recording the name of the person who applied the patch in the commit
