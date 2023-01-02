Given that I split Synfig's repo multiple submodules, syncing with Synfig's repo isn't as straight forward as git fetch & merge or rebase. So this page is to document how to keep this fork up to date

## Spliting Synfig's repo into a multi-repo
* https://stackoverflow.com/questions/17413493/create-a-submodule-repository-from-a-folder-and-keep-its-git-commit-history
* https://stackoverflow.com/questions/36386667/how-to-make-an-existing-directory-within-a-git-repository-a-git-submodule
* https://gist.github.com/korya/9047870
* https://stackoverflow.com/questions/70828266/add-a-sub-directory-as-another-repo

## Updating the main repo
* The idea is to do this about once per week
* Ideally I should create a script that keeps human intervention to running it and fixing conflicts
* https://stackoverflow.com/questions/57795704/applying-patches-across-repositories-with-different-commit-histories
* https://stuff-things.net/2015/03/25/patching-between-git-repos/
