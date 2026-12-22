# API reference

Include `<supertuple/api.h>` or the [single header](installation.md).
Names below are in `supertuple`. The tables show call forms. Follow the
[operations index](operations/README.md) for individual overloads and examples.

## Core types

| Type | Construction | Result |
| --- | --- | --- |
| `tuple_t<T...>` | `tuple_t(1, 2.5)` | `tuple_t<int, double>` |
| `ntuple_t<T, N>` | `ntuple_t(1, 2, 3)` | `ntuple_t<int, 3>` |
| `pair_t<T, U>` | `pair_t(1, true)` | `pair_t<int, bool>` |

For a tuple type `T`, `T::count` and `std::tuple_size_v<T>` give the number
of elements. `T::element_t<I>` and `std::tuple_element_t<I, T>` give the
declared element type. Indices are zero-based. All three types support
structured bindings. See [tuple types and ownership](tuples.md).

## Access and mutation

| Call | Result or effect |
| --- | --- |
| `get<I>(t)`, `get<T>(t)` | Reference to an element. The requested type must occur exactly once. |
| `set<I>(t, v)`, `set<T>(t, v)` | Assign `v` to the selected element. Returns `void`. |
| `tie(x, y, ...)` | Tuple of references to lvalues |
| `tie(array)` | For a C array lvalue of length `N`, an `ntuple_t<T&, N>` |

Use `auto&` to retain a reference from an lvalue. Plain `auto` copies the
value. For owned elements, `get` on a const lvalue returns a const reference,
and `get` on a mutable rvalue returns an rvalue reference.

## Structural operations

| Call | Result |
| --- | --- |
| `head(t)`, `last(t)` | Reference to the first or last element of a nonempty tuple |
| `tail(t)`, `init(t)` | Tuple excluding the first or last element of a nonempty tuple |
| `select(t, std::index_sequence<I...>{})` | Elements at the given indices, in that order |
| `append(t, x)`, `prepend(t, x)` | Tuple with `x` added at the end or beginning. An lvalue `x` produces a reference element. |
| `concat(a, b, ...)` | Elements of all inputs in order. With no arguments, returns an empty tuple. |
| `reverse(t)` | Elements in reverse order |

## Folds and scans

For `t = (x, y, z)`, the optional third argument `b` is the initial accumulator.

| Call | With `b` | Without `b` |
| --- | --- | --- |
| `foldl(t, f, b)` | `f(f(f(b, x), y), z)` | `f(f(x, y), z)` |
| `foldr(t, f, b)` | `f(x, f(y, f(z, b)))` | `f(x, f(y, z))` |
| `scanl(t, f, b)` | Starts with `b`, ends with the left fold | Starts with `x` |
| `scanr(t, f, b)` | Starts with the right fold, ends with `b` | Ends with `z` |

Without a base, the tuple must be nonempty. With a base, folding an empty
tuple returns the base and scanning it returns a one-element tuple.

## Callables and conversions

| Call | Result or effect |
| --- | --- |
| `apply(t, f, args...)` | Tuple of `f(element, args...)` results |
| `zip(a, b)` | Tuple of `pair_t` values, stopping at the shorter input |
| `zipwith(a, b, f)` | Tuple of `f(left, right)` results, stopping at the shorter input |
| `foreach(t, f, args...)`, `rforeach(t, f, args...)` | Call `f(element, args...)` in forward or reverse order. Returns `void`. |
| `forward(t, f)` | Result of one call `f(x, y, z)` for a three-element tuple |
| `U result = convert(t)` | Initialize `U` from the unpacked elements using braces |
| `to_std(t)`, `from_std(s)` | Convert between `tuple_t` and `std::tuple`, retaining declared element types |

Use [foreach](operations/foreach.md) for ordered side effects. The order of
calls in `apply` is unspecified. If extra arguments are reused across calls,
avoid passing an rvalue that the callable consumes on the first invocation.
