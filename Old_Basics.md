**NOTE:** this page is a work-in-progress. Not everything on this page is complete.

**This page refers to an out-of-date version of Lines, of which is not relevant to the latest version. This page is kept for purposes of providing previously non-existent documentation for older versions of Lines (v2.1.1 and below).**

Using Lines is simple. You need to install and run it, choose an option (or run a command), give input depending on what you're being asked by the program, and then you get output.

# Setup

**NOTE: The following steps only apply to Linux/UNIX-like systems.**

Before you start Lines, you need to install Lines. To do this, copy `lines` to `/bin` and `liblines` to `/lib64`. If you don't want to install Lines, then there's a little hack you can do to get lines to work.

For this little hack, you'll need to export a variable called `LD_LIBRARY_PATH`. This variable should contain the information of where the libraries Lines uses are.(e.g. `~/Desktop/Lines/src`). To export this variable, run the following command: `export LD_LIBRARY_PATH=/path/to/liblines.so`.

Note that this is only applicable to Linux (and perhaps other UNIX-like systems). This does not apply to Windows and other systems.


**NOTE:** Starting with Lines v2.1.1, there is a portable version. You can just run the portable version without installing anything.

# Using Lines

After you've installed Lines, you need to run `lines` or do `./lines_portable`. Once you've done that, you'll get a screen like the following shown below:

![Old main screen of lines](img/main_screen_old.png "Old Lines main screen")

## Options

You'll have several of the following options:

* 1-5
* 'help'
* 'about'
* 'exit'
* 'quit' (same as 'exit', only works for versions older than v2.1.1)

### Option 1
**Similar to:** 'coordinate'.
The coordinate command allows you to find a graph's equation, y-intercept, and slope. When you run this command, you will be asked for 2 coordinate points.

#### Inputting coordinate points in Lines
As you know, coordinate points are in the following format: (x, y). In Lines, you input coordinate points in the following format: x y. You **cannot** input coordinate points with parenthesis or commas. Doing so will result in undefined behaviour.

### The 'slope' command
The slope command is basically the same as the coordinate command, but with a few differences:

* To find the graph's equation and y-intercept, you need to input a slope and one coordinate point
* You are only finding the equation and y-intercept because you already know the slope