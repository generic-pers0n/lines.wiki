**NOTE: This page is documenting a feature from a development version of Lines. You should wait until this version of Lines is stable to use this feature.**

# What is the Lines API?
The Lines API is an API written in C++ that provides access to the libraries that Lines uses (for example, `liblines`). With this API, you can use almost all their functions (see Notes below).

# What platforms does the Lines API work on?
Right now, I can guarantee that the Lines API will work on Linux. There is a potential for the Lines API to work on other platforms, although efforts are mainly focused on other UNIX and UNIX-like systems for now.

# How do I use the Lines API?
To use the Lines API, first, you need to have the appropriate libraries installed and their headers. Here's a table below showing each header and what library it requires

| Header     | Required Library |
| ------------- | ------------- |
| `lines.h`  | liblines  |
| `util.h`  | liblines-util  |

If you're using g++ or similar, when compiling, you'll need to add the following flag to g++: `-l<library>`, replacing `<library>` with the library name you want to use. For example, if you're using `liblines`, you would add the following flag to g++: `-lliblines`.

# Notes
1. `liblines` is GPL licensed. They are intended for Lines use only, but with the API, you can use these libraries.

2. There are some internal functions that aren't available through the API. This could be for a number of reasons, including the fact that they may be an internal function.