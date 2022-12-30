
## Editing the build system

The build system is based on the autotools: autoconf, automake, and libtool

It is not expected that editing the build system is needed during core or studio development
The configure.ac and makefile.am files are not expected to be modified

### References

* [Autoconf Homepage](https://www.gnu.org/software/autoconf/)
* [Autoconf Macro Archive](https://www.gnu.org/software/autoconf-archive/index.html)

I've decided against including tutorials for the autotools here, because they'll get outdated over time and the build system is not meant to have frequent overhauls. The configure.ac and makefile.am files are also meant to be throughly documented, but feel free to ask for recommendations of updated tutorials in the [Building Support Forum](https://github.com/clynbu/clynbu/discussions/categories/building-support)