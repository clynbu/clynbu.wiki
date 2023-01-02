This list aims to fully document differences with the Synfig project

Some changes break compatibility without warning, so they are not suited for an already established project like Synfig. If a change is seen as harmful, please let us know on the [Development Forum](https://github.com/clynbu/clynbu/discussions) to find a solution that is satisfactory for all involved parties

## General
* URL references switched to Clynbu, except where referring to the original Synfig

## Core

## Studio

## Development

* Developer documentation is hosted in this wiki, instead of readthedocs.org . The reason is that the original setup requires git usage and waiting for pulls to be reviewed, but development documentation does not benefit from those barriers

* The main repository is organized by placing each software in it's own repo and pointing at it. This makes it easier to work with each component independently, for example if the ETL, core and studio are separate packages in a distro

* Trailing tab/space removal

### Building

Broadly speaking, the changes are that building process is simpler and documented for newcomers. This may have been achieved through the removal of of features

* The only supported building tools are the autotools, instead of also supporting CMake. Maintenance of multiple build systems requires more resources, the autotools check for features not versions, support more systems, and CMake's biggest benefit is Visual Studio support by default, which can be given through other means and there are dozens of alternatives. Also, verbose mode with Ninja also didn't work on coz's MSYS2 installation for unknown reasons

* Installing dependencies falls on the developer. Documentation is provided instead of pre-made shell scripts. Automated modification of systems is dangerous even without malice, as everyone makes mistakes; big projects who use scripts have many reviewers and defined procedures that minimize risk. Maintaining scripts consume resources better spent in other areas

* Building with the autotools is done separatedly from the source (an out of source build). This keeps the source directory clean

* Building is non-recursive per software (ETL, core, studio). This speeds up building and prevents errors

* configure.ac
    * Extensive comments added. Developers are not bound to be editing this file often, so it's easy to forget how it works
    * Append SHA1 commit to configure script revision. Serves as versioning for the configure.ac file, and since the functionality is available, why not use it?
    * Use C++ 20 compiler without GNU extensions, to allow use of new language features and avoid vendor lock-in
    * Prefer explicit arguments instead of implicit defaults. There's no guarantee developers will know the defaults
    * Removed unnecessary lines, such as repeated macros or non-working tests

* Updated ax_cxx_compile_stdcxx.m4
