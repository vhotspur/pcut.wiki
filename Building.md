# How to compile and install PCUT

I admit that the installation process is still very rudimentary if not-existent. I know about this and I am in process of fixing that.

## Linux
Simply running `make` shall build the library. New file, `libpcut.a` would appear in the root directory of the PCUT repository.

Running `make samples` would launch the provided self-tests. Part of the output shall be following lines stating that the produced output does not differ from the expected one:

	./simple.out ok.
	./suites.out ok.
	...

At the moment, automatic installation is not possible. If you want to install PCUT in a system-wide manner, copy all the headers from `include/' to your standard include directory (typically `/usr/include`) and copy the `libpcut.a` to library directory (`/usr/lib`).

## Windows

No automated script yet. But compiling `src/*.c`, `src/os/stdc.c` and `src/os/generic.c` should work.
