# How to compile and install PCUT

I admit that the installation process is still very rudimentary if not-existent. I know about this and I am in process of fixing that.

## Linux
Simply running `make` shall build the library. New file, `libpcut.a` would appear in the root directory of the PCUT repository.

Running `make check` would launch the provided self-tests. Part of the output shall be following lines stating that the produced output does not differ from the expected one:

	./simple.out ok.
	./suites.out ok.
	...

At the moment, only very simple installation is possible.
The target `install` of the default `Makefile` will install the library and the headers into `/usr/local/lib` and `/usr/local/include/pcut`.
If you wish to install somewhere else, you can override the `PREFIX`, `LIBDIR` or `INCLUDEDIR` variables in the Makefile.
For package maintainers, `DESTDIR` variable can be used in a standard manner.

## Windows

Currently, only project files for
[Bloodshed Dev-C++](http://www.bloodshed.net/devcpp.html)/[Orwell Dev-C++](http://orwelldevcpp.blogspot.cz/)
are available.
Copy the `contrib/pcut.dev` to the root directory of the repository checkout and you are ready to go.
Compiling shall work automatically from the editor and tests shall be built as well.

Otherwise, no automated script is available yet. But compiling `src/*.c`, `src/os/stdc.c` and `src/os/generic.c` should work.
