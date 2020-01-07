From Lines v2.0 to Lines v2.1.1, there was a new "clear" command that clears the screen. It would call the appropriate clear command depending on the OS. Whenever you would run this command, it would call the C library function `system()`.

`system()` allows a program to launch another one, but there are many problems with this. One fact would be that if you had an antivirus installed, it would block Lines from launching. Use of `system()` is discouraged and presents many issues.

Starting in Lines v3.0, `system()` is no longer used and the clear command is removed. This does not affect Lines v3.0 and future versions.