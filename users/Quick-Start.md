# Using the Stan Math Library

To use the Stan math library include exactly one of the following header files.

| include              | contents | also includes |
|----------------------|----------|---------------|
| `stan/math/prim.hpp` | primitives | n/a |
| `stan/math/rev.hpp`  | reverse-mode autodiff | `prim.hpp` |
| `stan/math/fwd.hpp`  | forward-mode autodiff | `prim.hpp` |
| `stan/math/mix.hpp`  | mixed-mode autodiff   | `prim.hpp, fwd.hpp, rev.hpp` |

These top-level header files ensure that all necessary traits files are included in the appropriate order.  For more detail, see 

* [Stack Overflow discussion](http://stackoverflow.com/questions/12732042/explicit-specialization-of-stditerator-traitschar-after-instantiation-c), 
* [Google forums topic on C preprocessor for handling order-dependent includes](https://groups.google.com/d/msg/stan-dev/-tfXUe4aaLc/gK4mLDZxAgAJ)
* [Math issue \#383: use preprocessor guards to error include order problems](https://github.com/stan-dev/math/issues/383)
