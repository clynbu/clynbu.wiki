How to keep this form up to date

## Monitoring changes
* To be done once per week
* Commits to be included are selected, merges that require manual intervention are to be registered
* Unit tests should be run to detect breaking changes
* Unit tests are to be created as regressions are found and as code changes, as in test-driven development
* _**Integration, system, user testing and more exists, but I haven't gotten there yet**_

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
