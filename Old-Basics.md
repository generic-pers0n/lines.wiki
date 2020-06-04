### There are a few notes you need to know regarding this page:

1. **This page is incomplete.**

2. **This page refers to an older version of Lines. As such, the relevancy of this information for newer version of Lines is most likely low.**

3. **This page is kept for the purposes of providing previously non-existent documentation for older versions of Lines (v2.1.1 and below).**

4. **This page was based on newer documentation for newer versions of Lines. Combined with the first reason above, you may see references or partial documentation to newer versions of Lines. Please ignore this.**

Using Lines is simple. You need to install and run it, choose an option (or run a command), give input depending on what you're being asked by the program, and then you get your output.

# Setup

**NOTE: The following steps only apply to Linux/UNIX-like systems.**

Before you start Lines, you need to install Lines. To do this, copy `lines` to `/bin` and `liblines` to `/lib64`. If you don't want to install Lines, then there's a little hack you can do to get lines to work.

For this little hack, you'll need to export a variable called `LD_LIBRARY_PATH`. This variable should contain the information of where the libraries Lines uses are.(e.g. `~/Desktop/Lines/src`). To export this variable, run the following command: `export LD_LIBRARY_PATH=/path/to/liblines.so`.

Note that this is only applicable to Linux (and perhaps other UNIX-like systems). This does not apply to Windows and other systems.


**NOTE:** Starting with Lines v2.1.1, there is a portable version. You can just run the portable version without installing anything.

# Using Lines

After you've installed Lines, you need to run `lines` or do `./lines_portable`. Once you've done that, you'll get a screen like the following shown below:

![Old main screen of lines](img/main_screen_old.png "Old Lines main screen")

## Inputting coordinate points in Lines
As you may know, coordinate points are in the following format: (x, y). In Lines, you **must** input coordinate points in the following format: x y. You **cannot** input coordinate points with parenthesis or commas. Doing so will result in undefined behavior.

### Inputting the slope of an equation in Lines
Typically, the slope of a linear graph is represented as _mx_. In Lines, when you need to input the slope, _only input the number_. Do **NOT** input the number with _x_. Doing so will also result in undefined behavior.

## Options

You'll have several of the following options:

* Options numbered 1-5
* 'help'
* 'about'
* 'exit'
* 'quit' (same as 'exit', only works for versions older than v2.1.1)

### Option 1
Option #1 allows you to find a graph's equation, y-intercept, and slope. When you run this command, you will be asked for 2 coordinate points. After inputting the 2 coordinate points, you will receive several answers: the equation (passing through the coordinate points), the slope of the equation, and the y-intercept of the equation (in a coordinate point form).

### Option 2
Option #2 is basically the same as option #1, but with a few differences:

* To find the graph's equation and y-intercept, you need to input a slope and only one coordinate point
* Really, you're only finding the equation and y-intercept because you already know the slope

## Generating Coordinate Points in Lines
Options 3, 4, and 5 allo you to generate coordinate points three different ways.

As with the ability to generate coordinate points many ways, you'll get the following abilities:

* Generate multiple coordinate points
* Generate a single coordinate point
* Write multiple coordinate points to a file (disabled in Lines v3.0)

### Option 3
Option 3 allows you to generate multiple coordinate points using one linear equation. These coordinate points will be shown on the screen.

To use this subcommand, you can simply type in the prompt '3'. Note that when running the option, you'll need to provide the slope and y-intercept of the equation you want to use along with the starting and ending numbers (for the x values). From there, Lines will automatically generate coordinate points in between those ranges.

### Option 4

This option is basically option #3, but instead of outputting your coordinate points to the screen, it outputs it to a file. This command asks for the same input as does option #3.

### Option 5
This option is similar option #3, but instead, it only generates one coordinate point. You still need to input the slope and coordinate point, but you only need to input one number as the x value to use when generating the coordinate point.
