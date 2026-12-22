# SuperTuple

[![MIT license](https://img.shields.io/badge/license-MIT-lightgrey.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/rodriados/supertuple)](https://github.com/rodriados/supertuple/releases/latest)
[![CI](https://img.shields.io/github/check-suites/rodriados/supertuple/master?logo=github)](https://github.com/rodriados/supertuple/actions)

SuperTuple is a header-only C++17 library for working with fixed-size tuples.
It combines heterogeneous storage and structured bindings with operations inspired
by Haskell lists.

## Motivation
As a functional-programming enthusiast, specially for [Haskell](https://www.haskell.org/),
I've always found it fascinating how some algorithms can be programmed in such a
descripitive way and yet be extremely performant. Not only so, it has always bothered
me how some solutions may look very clean when developed in a functional paradigm,
whereas quite clumsy otherwise.

**SuperTuple** provides memory-efficient tuple implementation, equivalent to a struct
containing the same types, designed for functional programming. The library emphasizes
clean, descriptive code with zero runtime overhead for many operations due to `constexpr`
evaluation. While `std::tuple` is versatile, it lacks the functional operations
and memory efficiency that **SuperTuple** provides.

## Features
- **Header-only**: Include a single header and you are ready to go.
- **Haskell-inspired API**: Familiar naming and behavior for functional programmers.
- **Template Metaprogramming**: Leverages compile-time evaluation for efficiency.
- **Composable**: Functions can be chained for expressive and readable code.
- **Zero Runtime Overhead**: Operations are evaluated at compile-time using `constexpr`.

## Example

To **sum the squares**, use `apply` to square each element, then `foldl` to add the results.
The `static_assert` checks the whole computation at compile time.

```cpp
#include <supertuple/api.h>

namespace st = supertuple;

constexpr auto numbers = st::tuple_t(1, 2, 3, 4);
constexpr auto squares = st::apply(numbers, [](auto x) { return x * x; });
constexpr auto sum = st::foldl(squares, [](auto a, auto b) { return a + b; });

static_assert(sum == 30);
```

## Install

Download [supertuple.h](https://github.com/rodriados/supertuple/releases/latest/download/supertuple.h)
and use `#include "supertuple.h"` in place of the include above. With CMake,
link `SuperTuple::SuperTuple` and include `<supertuple/api.h>`.
See the [installation guide](docs/installation.md) for both workflows.

## Choosing an operation

| Task | Functions |
| --- | --- |
| Access or update a field | [get](docs/operations/get.md), [set](docs/operations/set.md) |
| Refer to existing variables | [tie](docs/operations/tie.md) |
| Transform each element | [apply](docs/operations/apply.md) |
| Pass all elements to one call | [forward](docs/operations/forward.md) |
| Combine corresponding elements | [zip](docs/operations/zip.md), [zipwith](docs/operations/zipwith.md) |
| Reduce a tuple or keep intermediate results | [foldl, foldr](docs/operations/fold.md), [scanl, scanr](docs/operations/scan.md) |

If you already use `std::tuple`, you can keep your existing interfaces and
convert at the boundary with `from_std` and `to_std`. The closest equivalent
to `std::apply(f, t)` is `st::forward(t, f)`. See the
[migration guide](docs/interop.md) for differences in argument order and access.

## Further reading

- [Documentation](docs/README.md) · [All operations](docs/operations/README.md) · [Examples](docs/examples.md)
- [Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)
