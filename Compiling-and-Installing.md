# Compiling
There are two things you need to compile: Lines itself and liblines. Lines is found in the root directory while liblines is found in the `liblines` directory.

## Compiling Lines
To compile Lines, you need to first compile liblines. You need to run `make` for this. This will create a liblines.so file. Then, you'll need to install liblines after you've compiled it. To do this, run `sudo make install`.

Once you've finished that, you'll need to compile Lines. Run `make` to compile Lines. Once that's finished, you can go ahead and install Lines by running `sudo make install`.

**NOTE:** If you decide not to install liblines, then you'll need to need to recompile Lines. Run the following command: `g++ -o lines lines.cpp -L./path/to/liblines.so -llines`

# Notes
1. Lines is 64-bit only. I don't plan to make a 32-bit version any time soon.

2. When you run `sudo make install`, Lines and liblines will be available globally (to all users).

3. You need to install liblines before you can

4. Right now, Lines works best on UNIX and UNIX-like systems (Linux, macOS, FreeBSD, etc). You can try to compile Lines on Windows, but there is no guarantee that Lines will work on Windows.

5. An installer is a work-in-progress. This will only be for Windows.