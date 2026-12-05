These are results from the valgrind checks described at
https://www.stats.ox.ac.uk/pub/bdr/memtests/valgrind/README.txt

Rather than report memmory-access errors, this directory reports
other check errors.

Because valgrind intercepts computations to add checks, there are more
inteermediate stores and numerical computations may not have the
spurious accuracy of extended-precision arithmetic.  Similarly,
floating-point results may be NaN rather than NA (or v.v.).

Occasionally these are timing issues -- valgrind check runs are slow
and the manual warns never to check timings, especially elapsed timings.
