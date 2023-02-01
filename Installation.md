# How to install

## From binaries

## From source

### Quick building
If you have the sources, dependencies are installed, and you know what the following commands do, in the directories 'ETL', 'synfig-core', and 'synfig-studio' run

``./configure & make -rR & make install``

### Linux prerequisites

### Windows prerequisites
1. Install [MSYS2](https://www.msys2.org/)
2. Open a MSYS2 MSYS shell and execute repeatedly `pacman -Syuu` until no new updates are found
3. Open a MSYS2 MinGW shell (64-bit version preferred)
4. Follow the Compiling and linking instructions inside the MSYS2 MingGW shell
5. Regularly maintain your MSYS2 installation

### Install dependencies
* Optional
    * [ImageMagick](https://imagemagick.org/) to export
    * [Magick++](https://imagemagick.org/Magick++/)  to export
    * [FFmpeg](https://ffmpeg.org/)  to export
    * [Libavcodec (part of FFmpeg)](https://ffmpeg.org/)  to export
    * [Apple's vImage](https://developer.apple.com/documentation/accelerate/vimage)  to export
    * [Quasar DV Codec (libdv)](https://libdv.sourceforge.net/) to export
    * [libjpeg](https://ijg.org/) to export
    * [FreeType](https://freetype.org/) to render fonts
    * [Fontconfig](https://www.freedesktop.org/wiki/Software/fontconfig/) to render fonts
    * [HarfBuzz](https://harfbuzz.github.io/) to render non-latin characters
    * [OpenEXR](https://github.com/AcademySoftwareFoundation/openexr)
    * [Intltool](https://freedesktop.org/wiki/Software/intltool/) for internationalization (is this necessary? gnome migrated from it https://wiki.gnome.org/MigratingFromIntltoolToGettext )
* Required for development
    * [Autoconf](https://www.gnu.org/software/autoconf/)
    * [Automake](https://www.gnu.org/software/automake/)
    * [pkgconf](https://pkgconf.org/)
* Optional for development
    * [ccache](https://ccache.dev/)

### Obtaining the source
For development it's best to get the source from the repo through Git by doing

`git clone https://github.com/clynbu/clynbu.git`

If you want to build the software for end-users, it will be easier if the source is acquired from a tar archive release

### Compiling and linking (building)
From the base directory
1. Enter the directory 'build'
2. Run `../configure CXX="ccache g++"`
3. Run ``make -j $((`nproc`+1)) -rR``

'configure' will check your system, and based on the findings, create the 'Makefile', which has the build instructions for make. It will also generate headers from Autoheader output. 'CXX="ccache g++"' for the 'configure' script is needed if Ccache is desired to speed up repeated building and the compiler is GCC. Ccache also supports CLang with 'CXX="ccache clang++"'

'make' will invoke the commands to build the program. When called without a target argument like in this case, it will use the first target in the Makefile, which is usually 'all', meaning to build everything. The make argument '-j' runs parallel instances with 'nproc' returning the number of CPU cores then adding one. This speeds compilation and adding one extra job helps because of delays unrelated to CPU cores, but may cause problems due to file locking in some setups, for example, if building inside network directories, and can be modified or skipped in that case. '-r' disables implicit rules and '-R' disables implicit variables, which also speed up building

If you want a non-standard setup, the 'configure' script has generic options that can be seen by running 'configure --help'. Make also has multiple possible targets, with the default being 'all'. If you want your system to be responsive while compiling, you may want to use 'nproc'-1 instead, to keep one free CPU core

By default if you acquired the source from the repository you'll create a build optimized for debugging by default. If you acquired the source from a release tar archive the default will be a build optimized for performance

After building, you should be able to run the software, and this should suffice for development; however if the software is built with end users as the goal, continue with the next step

### Placing the software in your system

* Run `make install`

'make' is called with the target 'install' to copy the relevant files into the system. This will also invoke the 'all' target to make sure everything is built, but it's good practice to do this as a separate step because installing often requires elevated user privileges. By default, a full install is performed. Alternatively a stripped install can be performed, which will not include debugging symbols, making feedback less useful, in exchange for smaller executables in case you have significant space constraints

You could also install the software for a single user; the steps to take depend on your operating system and which version you are running, and not specified here. The install directory can be selected by giving 'DESTDIR=<directory>' as an argument for 'make install'. An example would be `make install DESTDIR=~/.local`

### Incremental builds
If you have previously built the software and then modified the source without the files of the build system, you can just run ``make -j $((`nproc`+1)) -rR & make install``

### Make targets
The following targets are explicitly supported:

* all: builds the ETL, Clynbu core, and Clynbu studio. Also called if 'make' is invoked with no target
* check: performs tests for each component. The components need to be built beforehand
* install: installs the ETL, Clynbu core, and Clynbu studio. It also builds the components if not already done
* install-strip: installs the ETL, Clynbu core, and Clynbu studio, then removes debugging symbols from compiled executables
* installcheck: performs installation tests. The components need to have been previously installed
* uninstall: removes all files previously installed. Needs to be run from the same build directory
* clean: removes all files generated by make
* disclean: TODO, is this really neeed?
* mostlyclean: TODO, is this really neeed?
* maintainer-clean: TODO
* dist: create distributions in .tar.xz format for ETL, Clynbu core, and Clynbu studio

## Editing the build system

This is only expected if software distribution needs to be modified. However to edit the build system, first you need to understand it:

The build system is requires the GNU Autotools: Autoconf, Automake, and Libtool. Their purpose is building across systems as easy as possible for the person who builds the program, not the person maintaining the build system

The required files are 'configure.ac' and 'Makefile.am', together with the 'build/m4' directory. Generated files 'Makefile.in', and 'configure' are needed to create the Makefile in the base directory, and are included in the source release, but are also in the repository for convenience. Other generated files are not distributed and need to be built if needed. Files generated by Aclocal are in the base directory, and the same goes for the 'configure~' file which is a backup of the 'configure' script. Auxiliary files added by Automake are placed in the 'build' directory to reduce clutter

This is the process to setup the build system in the absence of generated files:

From the base directory
1. Create the build files for the Extended Template Library
    a. Enter the 'ETL' directory
    b. Run `aclocal`
    c. Run `autoheader`
    d. Run `autoconf`
    e. Run `automake --add-missing`
2. Create the build files for Clynbu core
3. Create the build files for Clynbu studio
 
* Autopoint is a program that's part of the gettext project. It will add the needed files to build a project with gettext in the 'po' and 'build/m4' directories, plus the file ABOUT-NLS which is documentation about gettext. 

* Libtoolize is part of Libtool, which is used to build shared libraries. Libtoolize prepares the sources for this

* Autoheader is a program that's part of the Autoconf project, which will generate a file that will be appended to all header files as instructed in 'configure.ac'. By default it generates a 'config.h.in' file. This output is later used by the 'configure' script to generate the template header 
* Autoconf turns the 'configure.ac' text file into the file 'configure', a shell script that decides how to process source code according to the target system. This is done by passing 'configure.ac' through a macro processor, with support of 'aclocal.m4'. The 'configure' script will be generated with generic options that can be seen by running 'configure --help'

* Aclocal is a program that's part of the Automake project, which will gather all macros (text to be replaced according to a pattern) that are not part of Autoconf in an 'aclocal.m4' file. It will also generate the 'autom4te.cache' directory, a cache to speed up the autotools
* Automake takes a 'Makefile.am' text file, and produces a 'Makefile.in' file, used by 'configure' to generate a 'Makefile'. Automake depends on other files besides 'Makefile.am'. Some of these files are conditionally required, and while these files belong to other projects, Automake is distributed with them and are added by '--add-missing' in the 'build' directory

With generated files present, to update the build system run `autoreconf`. Autoreconf is a program that runs the above commands as needed, and is part of the Autoconf project

Our 'configure.ac' and 'Makefile.am' files are throughly commented, so with support of the linked references anyone should be able to adjust the build system. If any difficulties arise, please let us know in the [Building Support Forum](https://github.com/clynbu/clynbu/discussions/categories/building-support)

## Removing the software

* Run `make uninstall` from the same directory you invoked the 'install' target

The target 'uninstall' will remove all installed files. If you used 'DESTDIR' you will have to provide it here too. The empty directories remain, because the generated target does not assume which directories are safe to delete, but you may delete them if desired

## Rationale

TODO

* Autotools + make vs other build systems
    * Autotools test features, not versions
    * This means probing for system features will take more with the autotools, because while build systems usually check the presence and version of a feature, the autotools will run in addition a test trying to use the feature
    * Ninja is indeed faster for incremental builds than make, but at scales that don't matter for this project. See https://david.rothlis.net/ninja-benchmark/. Even the author of Ninja says so: https://neugierig.org/software/blog/2020/05/ninja.html

* build system organization

## References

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