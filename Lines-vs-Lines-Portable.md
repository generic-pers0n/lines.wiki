Ever since Lines v2.1.1, there's been a new portable version of Lines. Now, starting in v3.0, there's a bit of a change in the portable version. So what's the difference between these versions?

## Lines
This version of Lines is just the regular version of Lines. It includes liblines.so (for Linux) alongside Lines itself. Everything comes standard. See [Basics](Basics) for more details on how to use Lines.

## Lines Portable
This version of Lines is the same as the regular version. However, it doesn't need to be installed. You only get one file: lines (on Linux) or lines.exe (on Windows). In this version, everything also comes standard. See [Basics](Basics) for more details on how to use Lines.

There are a few notes:
1. Starting in v3.0, Lines now detects itself as being a portable version.
2. Also starting in v3.0, you now have the ability to build Lines Portable yourself. Before, you could not do this (but it was possible).
3. The Windows version (introduced in v3.0) is basically the portable version minus the markings. This is because there is a bit of trouble when making the regular version. (Windows versions are made with MinGW, **NOT** MSVC).