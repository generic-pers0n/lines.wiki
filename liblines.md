If you've looked through the Lines source before, you'll notice something called "liblines". It's pretty self explanatory: liblines is the main library for Lines.

Previously, liblines was not meant to be a general library, and for use with Lines only. You could think of liblines as a library for all the common core functions for Lines, but that's not the case anymore as with Lines v3.0 and later. However, liblines is still not suitable for use in some cases due to the licensing. Liblines is licensed under the standard GPL v3 or later, but if the GPL isn't a thing you need to worry about, then feel free to use liblines. However, yet again, **beware of the terms of the GPL v3** (or, at your choice, any later version).

# Functions and what they do in liblines
* `void coordinate(xcoor1, ycoor1, xcoor2, ycoor2)` - Generates the corresponding slope, y-intercept, and equation and prints them out for you<sup>1</sup>.
* `void slope(double xcoor, double ycoor, double slope)` - Generates the corresponding y-intercept and equation using a slope and coordinate points. This function will also print them out for you<sup>1</sup>

# Notes
<sup>1</sup>For the current state of affairs, I (generic-pers0n) plans to remove the ability for this function to automatically print to the screen.