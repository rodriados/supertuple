# Fold

## Definition

Perform left-fold or right-fold reduction over a tuple.

```cpp
decltype(auto) foldl(const T& tuple, F&& lambda);
decltype(auto) foldl(const T& tuple, F&& lambda, B&& base);
decltype(auto) foldr(const T& tuple, F&& lambda);
decltype(auto) foldr(const T& tuple, F&& lambda, B&& base);
```

## Category

Folding/Reduction Operations

## Description

`foldl` and `foldr` reduce a tuple to a single value by repeatedly applying a function. **foldl** processes elements left-to-right (first to last), while **foldr** processes right-to-left (last to first). Both versions support optional base values.

**Haskell equivalent:** `foldl :: (b -> a -> b) -> b -> [a] -> b` and `foldr`

## Syntax

```cpp
// Left-fold with base value
auto seeded = st::foldl(my_tuple, [](auto acc, auto x) { return acc + x; }, 0);

// Left-fold without base (uses first element)
auto unseeded = st::foldl(my_tuple, [](auto a, auto b) { return a + b; });

// Right-fold
auto right = st::foldr(my_tuple, [](auto a, auto b) { return std::pow(a, b); });
```

## Return Type

The type depends on the function return type and base value (if provided).

## Behavior

- **With Base:** Accumulator starts with base, applies function to each element sequentially.
- **Without Base:** Use a nonempty tuple. `foldl` starts with the first element and `foldr` with the last.
- **Left-Fold:** Processes `((...((base, a), b), ...), z)`.
- **Right-Fold:** Processes `(a, (b, (..., (z, base))))`.
- **Associativity:** Non-associative operations can give different results for the two directions.

## Use Cases

- Computing aggregate values (sums, products, min/max)
- String concatenation across elements
- Complex reductions requiring accumulation
- Building reduction-based algorithms
- Computing fixed-point calculations

## Example

```cpp
#include <supertuple/api.h>
#include <cmath>

namespace st = supertuple;

auto tuple = st::tuple_t(2, 3, 2);

// Left-fold: sum values
auto sum = st::foldl(
    st::tuple_t(1, 2, 3, 4),
    [](auto acc, auto x) { return acc + x; },
    0
);  // Result: 10

// Left-fold without base: multiply elements
auto product = st::foldl(
    st::tuple_t(2, 3, 4),
    [](auto a, auto b) { return a * b; }
);  // Result: 24

// Right-fold: compute powers
auto power = st::foldr(
    tuple,
    [](auto base, auto exp) { return std::pow(base, exp); }
);  // Result: 2^(3^2) = 512

// Geometry example: sum of squared elements
auto point = st::tuple_t(1.0, 2.0, 3.0);
auto sum_sq = st::foldl(
    st::apply(point, [](auto x) { return x * x; }),
    [](auto acc, auto sq) { return acc + sq; },
    0.0
);  // Result: 14.0
```

## Related Operations

- [scan](scan.md) — Like fold but returns intermediate results
- [apply](apply.md) — Transform elements before folding
- [accumulate pattern with apply/foldl](apply.md) — Common composition
