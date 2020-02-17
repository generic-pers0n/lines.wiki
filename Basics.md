**NOTE:** this page is a work-in-progress. Not everything on this page is complete.

Using Lines is simple. You need to install and run it, choose an option (or run a command), and give input depending on what you're being asked by the program.

# Setup

Before you start Lines, you need to install Lines. To do this, copy `lines` to `/bin` and `liblines` to `/lib64`. If you don't want to install Lines, then you'll need to export a variable called `LD_LIBRARY_PATH`. This variable should contain the information of where the libraries Lines uses are.(e.g. `~/Desktop/Lines/src`). To export this variable, run the following command: `export LD_LIBRARY_PATH=/path/to/liblines.so`.

Note that this is only applicable to Linux (and perhaps other UNIX-like systems). This does not apply to Windows and other systems.


**NOTE:** Starting with Lines v2.1.1, there will be a portable version. You can just run the portable version without installing anything.

# Using Lines

After you've installed Lines, you need to run `lines` or do `./lines_portable`. Once you've done that, you'll get a screen like the following shown below:

![Lines main screen](img/main_screen.png "The Lines main screen")

On older versions of Lines, you'll see a screen like this:

![Lines old main screen](img/main_screen_old.png "Old Lines main screen")

**Note**: For more information, see [(v2.1.1) Basics](Old-Basics.md) (non-existent page)

## Options

In Lines v3.0 and above, you'll have several of the following commands:

* 'coordinate'
* 'slope'
* 'gencoor'
* 'about'
* 'help'
* 'exit'

### The 'coordinate' command
The coordinate command allows you to find a graph's equation, y-intercept, and slope. When you run this command, you will be asked for 2 coordinate points.

#### Inputting coordinate points in Lines
As you know, coordinate points are in the following format: (x, y). In Lines, you input coordinate points in the following format: x y. You **cannot** input coordinate points with parenthesis or commas. Doing so will result in undefined behaviour.

### The 'slope' command
The slope command is basically the same as the coordinate command, but with a few differences:

* To find the graph's equation and y-intercept, you need to input a slope and one coordinate point
* You are only finding the equation and y-intercept because you already know the slope