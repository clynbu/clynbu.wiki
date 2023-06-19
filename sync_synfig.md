This page is to document how to keep this fork up to date

Requirements:
* Monitoring of changes, detection and resolution of breaking changes. This includes unit testing
* Documentation both about interfaces and unintuitive internal workings. This should be automated as much as possible

## Updating the main repo
* The idea is to do this about once per week
* Ideally I should create a script that keeps human intervention to running it and fixing conflicts

### Patching
Due to the number of changes, fetching and merging is likely to fail, so patches need to be used

* Record the SHA-1 of the last commit applied, together with it's date and time
* `git format-patch <SHA-1 of last commit commit> --full-index` creates a patch for each non-merge commit. '--full-index' uses entire blob object names instead of parts, which can prevent some conflicts
* `git am -3 --signoff < <patch file>` will apply the patch. The '-3' argument performs a three way merge, which can prevent some conflicts. The '--signoff' argument also recording the name of the person who applied the patch in the commit
