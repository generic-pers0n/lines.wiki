**NOTE:** this page is a work-in-progress. Not everything on this page is complete.

Using Lines is simple. You need to install and run it, choose an option (or run a command), and give input depending on what you're being asked by the program.

# Setup

**NOTE:** The following steps are only applicable to Linux/UNIX systems.

Setting up Lines is easy. You need to install Lines to /usr/bin or /bin, of which it will depend on your system. You also need to install liblines to /usr/lib64 or /lib64 (again, depends on your system).

**NOTE:** Starting with Lines v2.1.1, there is a portable version. You can just run the portable version without installing anything.

# Using Lines

After you've installed Lines, you need to run `lines` or do `./lines_portable`. Once you've done that, you'll get a screen like the following shown below:

![Main screen of lines](img/main_screen.png "The Lines main screen")

## Options

You'll have several of the following commands:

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