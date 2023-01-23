# How to install

## From binaries

## From source

### Quick building
If you have the sources, dependencies are installed, and you know what the following commands do, enter the directory 'src' and run

```./configure & make -rR & make install```

### Linux prerequisites

### Windows prerequisites
1. Install [MSYS2](https://www.msys2.org/)
2. Open a MSYS2 MSYS shell and execute repeatedly `pacman -Syuu` until no new updates are found
3. Open a MSYS2 MinGW shell (64-bit version preferred)
4. Follow the Compiling and linking instructions inside the MSYS2 MingGW shell
5. Regularly maintain your MSYS2 installation

### Install dependencies
* Required
    * [Autoconf](https://www.gnu.org/software/autoconf/)
    * [Automake](https://www.gnu.org/software/automake/)

* Optional
    * [ccache](https://ccache.dev/) ( recommended if developing ) 

### Obtaining the source
For development it's best to get the source from the repo through Git by doing

`git clone https://github.com/clynbu/clynbu.git`

If you want to build the software for end-users, it will be easier if the source is acquired from a tar archive release

### Compiling and linking (building)
From the base directory
1. Enter the directory 'src'
2. Run `configure CXX="ccache g++"`
3. Run ```make -j $((`nproc`+1)) -rR```

'CXX="ccache g++"' for the 'configure' script is needed if Ccache is desired to speed up repeated building and the compiler is GCC. Ccache also supports CLang with 'CXX="ccache clang++"'

The make argument '-j' runs parallel instances with 'nproc' returning the number of CPU cores then adding one. This speeds compilation and adding one extra job helps because of delays unrelated to CPU cores, but may cause problems due to file locking in some setups, for example, if building inside network directories, and can be modified or skipped in that case. '-r' disables implicit rules and '-R' disables implicit variables, which also speed up building

If you want a non-standard setup, the 'configure' script has generic options that can be seen by running 'configure --help'. In addition, options related to specific software are documented in the README file in the same directory. Make also has multiple possible targets, with the default being 'all'. If you want your system to be responsive while compiling, you may want to use 'nproc'-1 instead, to keep one free CPU core

By default if you acquired the source from the repository you'll create a build optimized for debugging by default. If you acquired the source from a release tar archive the default will be a build optimized for performance

After building, you should be able to run the software, and this should suffice for development; however if the software is built with end users as the goal, continue with the next step

### Placing the software in your system

* Run `make install`

By default, a full install is performed. Alternatively a stripped install can be performed, which will not include debugging symbols, making feedback less useful, in exchange for smaller executables in case you have significant space constraints

### Incremental builds
If you have built the software and then modified the source without modifying files in the 'autobuild' directory, you can just run ```make -j $((`nproc`+1)) -rR & make install``` in the 'src' directory

## Editing the build system

This is only expected if software distribution needs to be modified. However to edit the build system, first you need to understand it:

The build system is requires the GNU Autotools: Autoconf, Automake, and Libtool

Most files for the build system are in the directory 'autobuild' of the repository, and are not included in source releases. In that directory, the required files are 'configure.ac' and 'Makefile.am', together with the 'm4' directory. Generated files 'Makefile.in', and 'configure' are needed to create the Makefile in the 'src' directory, and are included in the source release, but are also in the repository for convenience. Other generated files need to be built, and are placed in the 'autobuild' repository, except for the 'configure~' file which is a backup of the 'configure' script

This is the process to setup the build system in the absence of generated files:

1. Enter the directory 'autobuild'
2. Run `aclocal`. Aclocal is a program that's part of the automake project, which will gather all macros (text to be replaced according to a pattern) that are not part of Autoconf in an 'aclocal.m4' file
3. Run `autoconf`. Autoconf turns the 'configure.ac' text file into the file 'configure', a shell script that decides how to process source code according to the target system. This is done by passing 'configure.ac' through a macro processor, with support of 'aclocal.m4'. The 'configure' script will be generated with generic options that can be seen by running 'configure --help'
4. Copy the generated 'configure' file to '../src'
5. Run `automake --add-missing`. Automake takes a 'Makefile.am' text file, and produces a 'Makefile.in' file, used by 'configure' to generate a 'Makefile'. Automake depends on other files besides 'Makefile.am'. Some of these files are conditionally required, and while these files belong to other projects, Automake is distributed with them and are added by '--add-missing'
6. Copy the generated `Makefile.in` file to '../src'

With generated files present, to update the build system run `autoreconf`. Autoreconf is a program that runs the above commands as needed, and is part of the Autoconf project. You'll need to copy the generated 'configure' and 'Makefile.in' files to '../src' afterwards

Our 'configure.ac' and 'Makefile.am' files are throughly commented, so with support of the linked references anyone should be able to adjust the build system. If any difficulties arise, please let us know in the [Building Support Forum](https://github.com/clynbu/clynbu/discussions/categories/building-support)

### References

* [MSYS2 Homepage](https://www.msys2.org/)
* [Autoconf Homepage](https://www.gnu.org/software/autoconf/)
* [Autoconf Macro Archive](https://www.gnu.org/software/autoconf-archive/index.html)
* [The Basics of Autotools - Gentoo Development Guide](https://devmanual.gentoo.org/general-concepts/autotools/index.html)
* [Best practices with autotools - Linux.com](https://www.linux.com/news/best-practices-autotools/)
* [Russ' Build System Coding Style](https://www.eyrie.org/~eagle/notes/style/build.html)
* https://stackoverflow.com/questions/10220946/pkg-check-modules-considered-harmful
* [Automake Homepage](https://www.gnu.org/software/automake/)
* [Make Homepage](https://www.gnu.org/software/make/)
* [Ccache Homepage](https://ccache.dev/)

If a useful reference is removed or outdated, first try to find a replacement with the useful information. If none is found, use the [Internet Archive's Wayback Machine](https://archive.org/web/). If it's not archived, discuss a possible removal on the [Developer Wiki Forum](https://github.com/clynbu/clynbu/discussions/categories/developer-wiki), and feel free to to ask for recommendations of updated references in the [Building Support Forum](https://github.com/clynbu/clynbu/discussions/categories/building-support)