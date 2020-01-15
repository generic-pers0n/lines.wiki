If you want to compile Lines yourself (e.g. for another UNIX/UNIX-like system), you'll need to know some information first. You'll need to know the dependencies required in order for Lines to work, what to do, and so on.

# Notes
1. Right now, Lines **only** compiles on Linux (and hopefully other UNIX/UNIX-like systems). It does **NOT** compile on Windows. This will be fixed in later versions, but that doesn't mean that Lines will **actually work** on Windows.

# Required Dependencies
* `liblines` (home-made)

For v3.0 and above

* `liblines` (home-made)
* `liblines-util` (home-made)
* `boost` (see [Compiling](https://github.com/generic-pers0n/lines/wiki/Compiling-and-Installing#compiling-lines) for notes below)

If a dependency has "(home-made)" next to it's name, then this means that dependency is also made by me.

# Compiling Lines
Before you get to actually compiling Lines, you'll need to have the Boost library installed. If you do, or are compiling v2.1.1 and below, go ahead and follow the instructions below.

## Compiling Dependecies

### v2.1.1 and below
Lines v2.1.1 and below only require one dependency: `liblines`. You will need to compile this library in order for you to compile and run Lines.

To compile `liblines` with Lines v2.1.1 and below, you simply need to run `make`. Then run `sudo make install` or `su -c "make install"`. Now you are ready to compile Lines.

## v3.0 and above
Required dependencies have changed for Lines v3.0 and above. There have been more dependencies added, so you'll have to compile more dependencies.

The way you compile `liblines` is unchanged (see instructions above), but you'll also need to compile a 2nd dependency, liblines-util. You'll actually need to compile this first before you compile `liblines`.

To compile `liblines-util`, you'll need to run `make`. To install it, you'll need to run `sudo make install` or `su -c "make install"`.

## Compiling Lines
**Note**: Compiling for either Lines v2.1.1 and below or v3.0 and above is the same. Follow the instructions below to compile any version of Lines.

To compile Lines is simple. You just need to run `make`. To install Lines, you need to run `sudo make install` or `su -c "make install"`. After that, you can run Lines by running `lines` and there you go!. You're all set!