# Current
Synfig uses scripts to 'prepare the environment'. I don't like how it's recommended to run those scripts without looking at what's going on; additionally it seems excessive for devs to support unlimited different configurations when it would be painless for users to adjust the building/install process. The only reason to do this is automatic deployment... and for those a simple script that just copies the behavior explained in the docs can be provided. Maybe Docker? Docker uses a Dockerfile to build a Docker Image, which is placed in a Docker container.

In the docs
* 1-setup-linux-native.sh
* 1-setup-osx-brew.sh
* 1-setup-windows-msys2.sh

Other files
* 1-install-vcpkg.bat (2 lines)
* 1-setup-nix.sh (4 years old)

All of these seem to be installs. I should just ax all these files and replace them with docs.

--------------------

For the second step, Synfig has a general cmake script, another for msys2 cmake, 1 for autotools debug, and 1 for autotools 'production'. Both run autobuild/build.sh . Then comes the typical configure & make steps.

At this stage you already pass all|etl|core|studio, and full|clean|configure|make .
Autoconf and automake, and the generated makefile.in and configure should be shipped with the source.
The developer runs configure which generates a makefile, and make.

-----------------

**I've been trying to improve the build system first. Switch the make process to top level building (merging ETL, synfig-core and synfig-studio) and having the autotools work on windows. Most changes are in ~/clynbu-wip/build. A new directory called src with copies of ELT, synfig-core and synfig-studio has also been added in the mean time**

# Needed / will do
* Top level reorganization as per https://github.com/coz-eduardo-hernandez/synfig/wiki/synfig_files
* SVG import support
* Custom units ( for rulers, etc. )
* Faster reordering of keyframes
* Fix bug that corrupts data with long previews

# Someday / nice to have
* Display selection dimensions
* Add tmpfs support for building?
* Merge the synfig and synfig-studio into a single executable / package