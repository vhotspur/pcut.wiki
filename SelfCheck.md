# Tests provided with PCUT
PCUT is accompanied by a bunch of tests checking its basic functionality.
They are stored in the `tests/` directory and below is a short description of each of them.

## Tested code
The library we want to test is stored in `tested.h` and `tested.c`.
The implementation is intentionally missing to demonstrate the error detection by PCUT.

## Basic functionality
The basic functionality is tested in `simple.c`.
In this file, only tests are created with very simple assertions.

## Grouping into test suites
Test cases can be grouped into test suites as is demonstrated in `suites.c`.
Here, all the suites are in a single file.

## Using more source files
With PCUT it is possible to have a single test binary consist of several source files.
This can be seen in `suite1.c`, `suite2.c` and `suite_all.c` that are all linked into a single executable.

## Set-up and tear-down
The possiblity to run a function after each test case is completed is tested in `teardown.c` file.

## Recovery from abnormal program termination
The framework shall continue work even if a test causes a null pointer dereference.
This is demonstrated in two files, `null.c` and `nullteardown.c`, testing whether the parent process survives and whether tear-down function is properly executed.
