## How to install

### Linux prerequisites

### Windows prerequisites
1. Install MSYS2 from https://www.msys2.org/
2. Open a MSYS2 MSYS shell and execute 'pacman -Syuu' until no new updates are found
3. Open a MSYS2 MinGW shell (64-bit version preferred)
4. Follow the Compiling and linking instructions inside the MSYS2 MingGW shell
5. Regularly maintain your MSYS2 installation

### Install dependencies

### Compiling and linking
From the base directory
* Enter the directory 'autobuild'
* Run 'configure', 'make' and 'make install'

If you want a non-standard setup, the 'configure' script has generic options that can be seen by running 'configure --help'. In addition, options related to specific software are documented in the README file in the same directory. Make also has multiple possible targets, with the default being 'all'

By default if you acquired the source from the repository you'll create a build optimized for debugging by default. If you acquired the source from a release tar file the default will be a build optimized for performance

### Placing the software in your system
This is what it's generally called installing.

By default, a full install is performed. Alternatively a stripped install can be performed, which will not include debugging symbols, making feedback from users less useful, in exchange for smaller executables in case you have significant space constraints

## Editing the build system

It is not expected that editing the build system is needed during core or studio development, however if you have to modify it, first you need to understand it:

The build system is requires the GNU Autotools: Autoconf, Automake, and Libtool

The files are in the directory 'autobuild'. In that directory, the required files are 'configure.ac' and 'Makefile.am', together with the 'm4' directory. Generated files 'aclocal.m4' and 'configure' are also in our official repository for convenience

This is the process to setup the build system in the absence of generated files:

1. Enter the directory 'autobuild'
2. Run 'aclocal'. Aclocal is a program that's part of the automake project, which will gather all macros (text to be replaced according to a pattern) that are not part of autoconf in an 'aclocal.m4' file
3. Run 'automake --add-missing'. Automake takes a 'Makefile.am' text file, and produces a 'Makefile.in' file, used by 'configure' to generate a 'Makefile'. The 'Makefile.am' is composed by variable definitions and rules, which are processed using perl. Automake has optional dependencies according to what you request from it, and while these come from other projects, Automake is distributed with them and are added by '--add-missing'
4. Run 'autoconf'. Autoconf takes the 'configure.ac' text file, and produces the file 'configure', a shell script that decides how to process source code according to the target system. This is done by passing 'configure.ac' through a macro processor. The 'configure' script will be generated with generic options that can be seen by running 'configure --help'


With generated files present, to update the build system run 'autoreconf'. Autoreconf is a program that runs the above commands as needed, and is part of the Autoconf project

Our 'configure.ac' and 'Makefile.am' files are throughly commented, so with support of the linked references anyone should be able to adjust the build system. If any difficulties arise, please let us know in the [Building Support Forum](https://github.com/clynbu/clynbu/discussions/categories/building-support)

### References

* [Autoconf Homepage](https://www.gnu.org/software/autoconf/)
* [Autoconf Macro Archive](https://www.gnu.org/software/autoconf-archive/index.html)
* [The Basics of Autotools - Gentoo Development Guide](https://devmanual.gentoo.org/general-concepts/autotools/index.html)
* [Best practices with autotools - Linux.com](https://www.linux.com/news/best-practices-autotools/)
* [Russ' Build System Coding Style](https://www.eyrie.org/~eagle/notes/style/build.html)
* https://stackoverflow.com/questions/10220946/pkg-check-modules-considered-harmful
* [Automake Homepage](https://www.gnu.org/software/automake/)
* [Make Homepage](https://www.gnu.org/software/make/)

If a useful reference is removed or outdated, first try to find a replacement with the useful information. If none is found, use the [Internet Archive's Wayback Machine](https://archive.org/web/). If it's not archived, discuss a possible removal on the [Developer Wiki Forum](https://github.com/clynbu/clynbu/discussions/categories/developer-wiki), and feel free to to ask for recommendations of updated references in the [Building Support Forum](https://github.com/clynbu/clynbu/discussions/categories/building-support)