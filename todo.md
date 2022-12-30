
Synfig uses scripts to 'prepare the environment'. I don't like how it's recommended to run those scripts without looking at what's going on; additionally it seems excessive for dev support. Only reason to do this is for automatic deployment... which may be happening but no one is told about it. Maybe Docker? Docker uses a Dockerfile to build a Docker Image, which is placed in a Docker container.

In the docs
* 1-setup-linux-native.sh
* 1-setup-osx-brew.sh
* 1-setup-windows-msys2.sh

Other files
* 1-install-vcpkg.bat (2 lines)
* 1-setup-nix.sh (4 years old)

All of these seem to be installs. I should just ax all these files and replace them with docs.