The diagnostics package, probably not involved here, rounds the mean to 6
digits, using an internal function round2(). I mention it because it might
be helpful if, however rounding is done, all UV-CDAT packages did rounding
the same way. That applies to the algorithms for computing a mean, as well
as rounding.

In the diagnostics, one thing which is not done but which would be helpful,
is to store the unrounded mean in the output NetCDF file, probably as
another attribute so that the rounded mean would be known by, and used by,
future runs of UV-CDAT graphics.