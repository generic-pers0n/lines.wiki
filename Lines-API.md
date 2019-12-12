**NOTE: This page is documenting a feature from a development version of Lines. Everything in this page isn't final and is expected to change as the feature changes.**

# What is the Lines API?
The Lines API is an API written in C++ that provides access to the libraries that Lines uses (for example, `liblines`). With this API, you can use almost all their functions (see Notes below).

# What platforms does the Lines API work on?
Right now, I can guarantee that the Lines API will work on UNIX and UNIX-like systems (FreeBSD, Linux, etc). There is a potential for the Lines API to work on Windows, but I'm NOT guaranteeing that. It would have to be through Cygwin or MinGW probably.

# How do I use the Lines API?
To use the Lines API, first, you need to have the appropriate libraries installed and their headers. For example, if you want to use liblines, you'll need to have that installed and you'll need the appropriate file, `lines-api.h`, installed.

If you're using g++ or similar, when compiling, you'll need to add the following flag to g++: `-l<library>`, replacing `<library>` with the library name you want to use. For example, if you're using `liblines`, you would add the following flag to g++: `-lliblines`.

# Notes
1. `liblines` is GPL licensed. They are intended for Lines use only, but with the API, you can use these libraries.

2. There are some internal functions that aren't available through the API. This could be for a number of reasons, including the fact that they may be an internal function.