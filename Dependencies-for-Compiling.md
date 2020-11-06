Lines has only two dependencies that it uses: liblines and Boost. Before Lines v3.0, liblines
was the only dependency for Lines.

# Compile Time Dependencies

While liblines and Boost may be both dependencies for Lines, you need to use a certain version
of them in order for them to work. Here is a table of dependencies and their required minimum
versions:

| Dependency | Minimum version required          | Recommended version                                  |
| ---------- | --------------------------------- | ---------------------------------------------------- |
| liblines   | v3.0 or later<sup>1</sup>         | The version equivalent with Lines<sup>1</sup>        |
| Boost      | 1.50 or later<sup>2</sup>         | 1.53 or later<sup>3</sup>                            |

## Dependencies for liblines
liblines does not depend on any other libraries.

## Notes

<sup>1</sup>liblines is versioned after the version of Lines it's released aside with (for example, if
Lines v3.0 was released, then it would come with liblines v3.0, and so on). Intercompatibility
between Lines and liblines is somewhat promised starting with v3.0, although intercompatibility
is not the best. For example, you may need to recompile Lines if it was previously compiled with

<sup>2</sup>This will be made as an optional dependency for the rest of the v3.x series. Lines 4.0 and later
will require this dependency if you want multiprecision precision, but otherwise will be not required.

<sup>3</sup>As planed with Lines 4.0, multiprecision is coming to Lines (as an optional feature).
There is a possibility with multiprecision in Boost, which was introduced in Boost 1.53. Right
now, Lines needs at least Boost 1.50 or later in order to function properly.

# Runtime Dependencies
Neither Lines nor liblines requires any runtime dependencies.