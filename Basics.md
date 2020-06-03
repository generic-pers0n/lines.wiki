**NOTE:** this page is a work-in-progress. Not everything on this page is complete.

Using Lines is simple. You just need to install and run it (in some cases you only need to install it), choose an option (or run a command), and give input depending on what you're being asked by the program.

# Setup and Installation

## UNIX and Linux

Setting up Lines is easy. You just need to install Lines to /usr/bin, with liblines being installed to /usr/lib64 (or just /usr/lib).

**NOTE:** Starting with Lines v2.1.1, there is a portable version. You can just run the portable version without installing anything.

## Windows and ReactOS

There is not setup required. You do not need to install Lines to any directory. You can simply run it from the command prompt without issue.

# Using Lines

After you've installed Lines, you need to run `lines` or do `./lines_portable`. Once you've done that, you'll get a screen like the following shown below:

![Main screen of lines](img/main_screen.png "The Lines main screen")

## Inputting coordinate points in Lines
As you may know, coordinate points are in the following format: (x, y). In Lines, you **must** input coordinate points in the following format: x y. You **cannot** input coordinate points with parenthesis or commas. Doing so will result in undefined behavior.

### Inputting the slope of an equation in Lines
Typically, the slope of a linear graph is represented as _mx_. In Lines, when you need to input the slope, _only input the number_. Do **NOT** input the number with _x_. Doing so will also result in undefined behavior.

## Options

You'll have several of the following commands:

* 'coordinate'
* 'slope'
* 'gencoor'
* 'about'
* 'help'
* 'exit'

### The 'coordinate' command
The coordinate command allows you to find a graph's equation, y-intercept, and slope. When you run this command, you will be asked for 2 coordinate points. After inputting the 2 coordinate points, you will receive several answers: the equation (passing through the coordinate points), the slope of the equation, and the y-intercept of the equation (in a coordinate point form).

Sample output:

```
>> coordinate
Enter coordinate point 1: 1 2
Enter coordinate point 2: 3 4
The equation of this graph is y=x+1
The slope of this graph is 1
The y-intercept of this graph is (0, 1)
```

### The 'slope' command
The slope command is basically the same as the coordinate command, but with a few differences:

* To find the graph's equation and y-intercept, you need to input a slope and one coordinate point
* Really, you are only just finding the equation and y-intercept because you already know the slope

This command will ask you to input one coordinate point. As before, do NOT put the coordinate point in its standard format. Doing so will cause undefined behaviour.

**Note**: When inputting the slope to find the equation and y-intercept, if the slope is 1, do **NOT** input x. Doing so will, again, result in undefined behaviour.

Sample output:

```
>> slope
Enter the slope of the graph: 1
Enter the coordinate point to use: 10 11
The equation of this graph is y=x+1
The slope of this graph is 1
The y-intercept of this graph is (0, 1)
```

### The 'gencoor' command
The gencoor command allows you to generate coordinate points two different ways. In previous versions of Lines, this used to be three different ways.

As with the ability to generate coordinate points many ways, you'll also get the following subcommands:

* default
* single

The following subcommands exist in gencoor, but are subject to removal and are currently disable:

* write

#### The 'default' subcommand
The default subcommand allows you to generate multiple coordinate points using one linear equation. These coordinate points will be shown on the screen.

To use this subcommand, you can run it as the following: ```gencoor default```. Note that when running the command, you'll need to provide the slope and y-intercept of the equation you want to use along with the starting and ending numbers (for the x values). From there, Lines will automatically generate coordinate points in between those ranges.

**Note:** As a cuurent limitation, you cannot use any numbers containing decimals. You must solely use integers, of which can be negative.

Sample output #1 (with postivie numbers):
```
>> gencoor default
What is the slope? 1
What is the y-intercept? 2
What number do you want to start at? 20
What number should be the maximum generated (no decimals)? 25
(20, 22)
(21, 23)
(22, 24)
(23, 25)
(24, 26)
(25, 27)
```

Sample output #2 (with both positive and negative numbers):
```
>> gencoor default
What is the slope? 1
What is the y-intercept? 2
What number do you want to start at? -2
What number should be the maximum generated (no decimals)? 2
(-2, 0)
(-1, 1)
(0, 2)
(1, 3)
(2, 4)

```

#### The 'single' subcommand
This subcommand is similar the the 'default' subcommand, but only generates one coordinate point. You still need to input the slope and coordinate point, but you only need to input one number as the x value to use when generating the coordinate point.

To use this subcommand, you can run it as the following: ```gencoor single```.

**Note:** Unlike in ```gencoor default```, ```gencoor single``` allows you to input a decimal, whether negative or positive.

Sample output #1 (with positive integers):
```
>> gencoor single
What is the slope and y-intercept? 1 2
What is the number that x will be? 2
(2, 4)
```

Sample output #2 (with negative integers):
```
>> gencoor single
What is the slope and y-intercept? -1 -10
What is the number that x will be? -2
(-2, -8)
```

Sample output #3 (with positive decimals):
```
>> gencoor single
What is the slope and y-intercept? 2.5 10.35
What is the number that x will be? 1.6
(1.6, 14.35)
```

Sample output #4 (with negative decimals):
```
>> gencoor single
What is the slope and y-intercept? -10.625 -3.36
What is the number that x will be? -20.4
(-20.4, 213.39)

```

#### The 'write' subcommand

**Note**: This command has been disabled. It was present throughout beta versions of Lines v3.0

This subcommand is basically the 'default' subcommand, but instead of outputting your coordinate points to the screen, it outputs it to a file. This command asks for the same input as does the 'default' subcommand.

In Lines v2.1.1, there was an option with the same functionality. However, as a programmer would know, system() is not a good function to use. Unfortunately, in Lines v2.1.1, the functionality behind that option used system() to move the file, which wasn't a good idea. But also, aside from other things, there was also another big road block: with the removal of system(), we couldn't write the file to where we actually wanted: the desktop. Therefore, because of all these things, it was decided to disable the 'write' subcommand in Lines v3.0. After doing so, that subcommand then became in jeopardy: '