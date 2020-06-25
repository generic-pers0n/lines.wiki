If you want to compile Lines yourself, then you've come to the right page. Below, you'll find a little tutorial on how to compile Lines and about information about the build targets, including build targets that are planned to be included in v3.1.

# Prerequisites for Compiling Lines
Before you start compiling Lines, you'll need to have `make` installed. You'll also need a C++ compiler with at least C++ 11 support, although I (generic-pers0n) recommend a compiler with the latest standards support (C++ 17).

**In other words**: You need at least GCC 4.8.1 or higher to compile Lines. The recommended version of GCC that you should use is GCC 6.1. Any higher version will also work.

**Fun fact**: Believe it or not, the version of GCC used to create the provided Linux binaries actually varies because they are not always produced on the same system.

## Required Dependencies
**Versions prior to v3.0**:
* `liblines` (home-made)

**Versions v3.0 and above**:

* `liblines` (home-made)
* `boost`

# Compiling Lines

Before you get to actually compiling Lines, you'll need to have the Boost library installed. If you do, or are compiling v2.1.1 and below, then you do not need to have Boost installed.

## Compiling liblines
As required to build Lines, you'll also need to compile liblines. liblines is the backing library for Lines that allows it to do its calculations and so.

The process of compiling liblines has remained unchanged between Lines v2.1.1 and below and Lines v3.0 and above. To compile `liblines` with Lines v2.1.1 and below, you simply need to run `make`. Then run `sudo make install` or `su -c "make install"`. Now you are ready to compile 

## Compiling Lines
**Note**: Compiling for either Lines v2.1.1 and below or v3.0 and above is the same. Follow the instructions below to compile any version of Lines.

To compile Lines is simple. You just need to run `make`. To install Lines, you need to run `sudo make install` or `su -c "make install"`. After that, you can run Lines by running `lines` and there you go! You're all set!

# Build Targets
`lines`: The default build target. **Note**: starting in v3.1, this builds a position independent binary (or position independent executable, PIE for short) and do not have debug information. Previous versions had debug information built into their binaries and were not position independent.

`portable` (v2.1.1+): This target builds portable version of Lines. **Note**: starting in Lines v3.0, Lines is able to detect if it's a portable version by detecting if the `PORT` macro is defined. In v2.1.1, this is not the case.

`install`: This target installs Lines to the necessary system directories on Linux/UNIX like systems.

## Proposed Targets
`clean` (v3.1+): This target cleans up any made binaries for liblines and Lines.
`no-pie` (v3.1+): This target produces a non position independent binary.
`debug` (v3.1+): This target produces a binary suitable for debugging. You'll also notice