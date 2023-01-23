## Legend
* +: keep in the top level directory
* A: create
* <: move to dir
* -: delete

Subdirectories in the top level directory at the time of the fork:

* .github/ (GitHub-related files) +
* .tx/ (Transifex project files) < old
* .vscode/ (Visual Studio Code files) < old
* ETL/ (Synfig's Extended Template Library source files) +
* autobuild/ (autotools build files) < old
* bugs/ (old bug management files) < old
* cmake/ (CMake-related files ) < old
* old/ (new directory for files to review) A
* packaging/ (Nullsoft Scriptable Install System for Windows files) < old
* perf/ (Performance tests) < old
* snap/ (Canonical's Snapcraft app store files) < old
* synfig-core/ (Synfig CLI and lib source) +
* synfig-docs/ (Old Synfig's documentation) < old
* synfig-osx/ (Synfig's macOS launcher files) < old
* synfig-studio/ (Synfig GUI source) +
* vcpkg-ports/ (vcpkg package manager for Visual Studio files) < old

Files in the top level directory at the time of the fork:

* .gitignore (untracked file specification) +
* .travis.yml (Travis CI continuous integration service configuration) < old
* .valgrind (Valgrind's output) -
* 1-install-vcpkg.bat (First step to build using vcpkg) < old
* 1-setup-linux-native.sh (First step to build in native Linux) < old
* 1-setup-nix.sh (First step to build on non-Linux non-macOS non-MSYS2 POSIX-like systems) < old
* 1-setup-osx-brew.sh (First step to build on macOS homebrew) < old
* 1-setup-windows-msys2.sh (First step to build on MSYS2) < old
* 2-build-cmake.sh (Second step with CMake) < old
* 2-build-debug.sh (Second step for debug build with autotools) < old
* 2-build-msys-cmake.sh (Second step for CMake under MSYS2) < old
* 2-build-production.sh (Second step for production build with autotools) < old
* 3-package-osx-dmg.sh (Third step to build the .dmg file for macOS) < old
* CMakeLists.txt (CMake configuration file) < old
* ChangeLog-development.md (Commit changelog, intended for devs) < old
* ChangeLog-generate.sh (Changelog generator) < old
* ChangeLog-split.sh (Split changelog per source component i.e. ETL, synfig core, and synfig studio) < old
* ChangeLog.last_id (Keeps track of the last ID in the changelog) < old
* ChangeLog.md (User changelog) < old
* LICENSE (Copy of the GPLv3) +
* PACKAGING.md (Description of Synfig Studio intended to be included in packages) < old
* README.md (Synfig project readme file) +
* appveyor.yml (AppVeyor continuous integration service configuration) < old
* build.conf.sample (Sample build.conf file that can be used when building with the autotools) < old
* travis.sh (Script to assist with Travis CI integration) < old
* vcpkg.json (vcpkg manifest file) < old
* version-bump.sh (Helper script to update version numbers in the sources) < old
* version-release.sh (Helper script to create a release from a testing branch) < old

Directories to be created after moving files to 'old/':

* build/ (new build / dist / packaging directory)
* devtools/ (new directory for miscellaneous Synfig development tools)

## Process
The idea is to do the changes above, then go through the 'old/' and review each file for usefulness. Outcomes can be things such as deletion, moving to another directory such as 'build/' or 'devtools/' or merging with other files, but there are no rules.

At the end, 'old/' is deleted and the top-level directory should be documented, however documenting nested directories is overkill and too much work.

## References
* [.github directory overview](https://stackoverflow.com/questions/60507097/is-there-an-overview-of-what-can-go-into-a-github-dot-github-directory/61301254#61301254)
* [Transifex's "Using the client" docs](https://developers.transifex.com/docs/using-the-client)