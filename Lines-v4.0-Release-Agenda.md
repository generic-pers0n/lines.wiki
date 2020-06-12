## There are a few things to note on this page:
1. This page is incomplete

Below is the release agenda for Lines v4.0. Note that it is indeed extremely early to be releasing this information, but this is a draft. **Things on this page are subject to change and what you see here is NOT final unless otherwise stated**.

# New features/additions
* Add memory spaces (more on that below)
* Add "input modifiers" (more on that below)
* Add new numerical data type that switches between the different built-in ones.
* Add support for remembering the last answer
* Add basic arithmetic functions on the command line (limited to 2 numbers only).

# Changes
* Eventually expand fraction support for inputs

# Removals
* The gencoor subcommand 'default' will be removed. Use 'gencoor' (without subcommands) instead.

# Release Date
N/A.

# Notes

## Memory Spaces
Memory spaces are a (proposed) feature in Lines that allow you to use the basic memory functions on a calculator. You can:
1. Add or remove a number from a memory space
2. Retrieve a number from a memory space
3. Clear an entire memory space
4. Change the precision of a memory space
5. Maybe a lot more to come...

In Lines, you will be given one Memory Space to start off with, without limitations of any sort. It will be empty with no numbers. The default precision will be set for whole numbers only, negative or positive (`int` for developers). However, you are not limited to that amount of precision. The amount of precision can be changed, all the way to the highest maximum setting (`long double` for developers, or potentially some other object from the GMP library or so).

For developers, Memory Spaces will be available in liblines, meaning that you can also write a program that takes advantage of a memory space as well. Do be aware that liblines is licensed under the GPL v3 (or, at your choice, any later version), and not the LGPL v3.

## Input modifiers
Input modifiers are keywords that will automatically retrieve a value from somewhere, whether it be from a memory space or from the last answer. They can be a powerful feature and will allow for more ease of use for Lines.