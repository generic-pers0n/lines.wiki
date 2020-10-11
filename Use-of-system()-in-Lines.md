From Lines v2.0 to Lines v2.1.1, there was a new "clear" command that clears the screen. It would call the appropriate clear command depending on the OS. Whenever you would run this command, it would call the C library function `system()`. Not only that, but there was also a use of `system()` in Lines that would move a file to the user's desktop using the appropriate move commands (e.g. `mkdir`, `md`, etc).

`system()` allows a program to launch another one, but there are many problems with this. One fact would be that if you had an antivirus installed, it would block Lines from launching (as what I heard). In other cases, with all other issues aside, `system()` can be exploited and can cause a security risk. Use of `system()` is discouraged and presents many issues.

An alternative to `system()` is the `exec()` family of functions, which are better to use and can't easily be exploited as `system()`. Next time Lines has to execute an external program, the appropriate `exec` function will be used instead.

Starting in Lines v3.0, the clear command, along with writing coordinate points to a file, have been removed and disabled, therefore removing the use of `system()` entirely. In Lines v3.1, writing coordinate points to a file has been removed in its entirety.
