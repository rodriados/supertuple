# Scan

## Definition

Perform left-scan or right-scan reduction over a tuple, returning intermediate steps.

```cpp
decltype(auto) scanl(const T& tuple, F&& lambda);
decltype(auto) scanl(const T& tuple, F&& lambda, B&& base);
decltype(auto) scanr(const T& tuple, F&& lambda);
decltype(auto) scanr(const T& tuple, F&& lambda, B&& base);
```

## Category

Folding/Reduction Operations

## Description

`scanl` and `scanr` are like `foldl` and `foldr`, but instead of returning only the final result, they return a tuple containing all intermediate accumulator values. This is useful for seeing the progression of a reduction.

**Haskell equivalent:** `scanl :: (b -> a -> b) -> b -> [a] -> [b]` and `scanr`

## Syntax

```cpp
// Left-scan with base
auto seeded = st::scanl(my_tuple, [](auto acc, auto x) { return acc + x; }, 0);

// Left-scan without base
auto unseeded = st::scanl(my_tuple, [](auto a, auto b) { return a + b; });

// Right-scan
auto right = st::scanr(my_tuple, [](auto a, auto b) { return a + b; });
```

## Return Type

A tuple containing all intermediate accumulator values, one more element than input (includes base).

## Behavior

- **With Base:** `scanl` starts with the base. `scanr` ends with the base.
- **Without Base:** `scanl` starts with the first element. `scanr` ends with the last. Both require a nonempty tuple.
- **Length:** Result has N+1 elements (with base) or N elements (without base).
- **Intermediate Values:** All accumulator states are preserved in result tuple.

## Use Cases

- Tracking cumulative sums or running totals
- Computing prefix sums (scanl) or suffix sums (scanr)
- Observing intermediate states of a computation
- Building sequences of partial results
- Cumulative statistics (running average, max, etc.)

## Example

```cpp
#include <supertuple/api.h>

namespace st = supertuple;

// Running sum / prefix sum
auto input = st::tuple_t(1, 2, 3, 4);
auto running_sum = st::scanl(
    input,
    [](auto acc, auto x) { return acc + x; },
    0
);  // Result: (0, 1, 3, 6, 10)

// Without base: starts with first element
auto prefixes = st::scanl(
    st::tuple_t(1, 2, 3),
    [](auto acc, auto x) { return acc + x; }
);  // Result: (1, 3, 6)

// Multiplying elements with intermediate products
auto products = st::scanl(
    st::tuple_t(2, 3, 4),
    [](auto acc, auto x) { return acc * x; },
    1
);  // Result: (1, 2, 6, 24)

// Right-scan: suffix operations
auto suffixes = st::scanr(
    st::tuple_t(1, 2, 3),
    [](auto x, auto acc) { return x + acc; },
    0
);  // Result: (6, 5, 3, 0)
```

## Related Operations

- [fold](fold.md) — Compute only final result, not intermediate steps
- [apply](apply.md) — Transform elements before scanning
- Composition with fold for post-processing results

