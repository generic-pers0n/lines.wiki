From Lines v2.0 to Lines v2.1.1, there was a new "clear" command that clears the screen. It would call the appropriate clear command depending on the OS. Whenever you would run this command, it would call the C library function `system()`. Not only that, but there was also a use of `system()` in Lines that would move a file to the user's desktop using the appropriate move commands (e.g. `mkdir`, `md`, etc).

`system()` allows a program to launch another one, but there are many problems with this. One fact would be that if you had an antivirus installed, it would block Lines from launching. Use of `system()` is discouraged and presents many issues.

Starting in Lines v3.0, the clear command, along with writing coordinate points to a file, have been removed and disabled, therefore removing the use of `system()` entirely.
