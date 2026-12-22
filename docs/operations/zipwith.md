# Zipwith

## Definition

Combine two tuples element-wise using a custom function.

```cpp
decltype(auto) zipwith(const T& first, const U& second, F&& lambda);
decltype(auto) zipwith(T&& first, U&& second, F&& lambda);
```

## Category

Transformation Operations

## Description

`zipwith` combines two tuples by applying a function to paired elements at the same indices. Unlike `zip` which creates pairs, `zipwith` lets you specify how to combine elements. This is the generalized form of zip.

**Haskell equivalent:** `zipWith :: (a -> b -> c) -> [a] -> [b] -> [c]`

## Syntax

```cpp
auto combined = st::zipwith(first, second, [](auto a, auto b) { return a + b; });
```

## Return Type

A new tuple where each element is the result of the function applied to paired elements from the input tuples.

## Behavior

- **Creates New:** Returns a separate result. Rvalue inputs may be moved from.
- **Element-Wise Function:** Function receives paired elements from same index.
- **Length:** Result size is `min(size_first, size_second)`.
- **Move Support:** When both inputs are mutable rvalues, their owned elements can be moved.
- **Type Inference:** Result element type inferred from function return type.

## Use Cases

- Element-wise arithmetic (addition, subtraction, multiplication)
- Coordinate-wise operations (dot products, cross products)
- Combining results with custom logic
- Distance/similarity calculations
- Building reduction-ready combinations

## Example

```cpp
#include <supertuple/api.h>
#include <cmath>

namespace st = supertuple;

auto first = st::tuple_t(1, 2, 3);
auto second = st::tuple_t(10, 20, 30);

// Element-wise addition
auto sum = st::zipwith(first, second, [](auto a, auto b) { return a + b; });
// Result: (11, 22, 33)

// Element-wise multiplication
auto product = st::zipwith(
    first, second,
    [](auto a, auto b) { return a * b; }
);  // Result: (10, 40, 90)

// Geometry: difference calculation
auto p1 = st::tuple_t(1.0, 2.0, 3.0);
auto p2 = st::tuple_t(4.0, 5.0, 6.0);
auto diff = st::zipwith(p1, p2, [](auto x, auto y) { return y - x; });
// Result: (3.0, 3.0, 3.0)

// Distance calculation pattern: squared differences
auto squared_diffs = st::zipwith(
    p1, p2,
    [](auto x, auto y) { return (y - x) * (y - x); }
);  // Result: (9.0, 9.0, 9.0)

// Sum of squared differences (combine with fold)
auto sum_of_sq_diffs = st::foldl(
    squared_diffs,
    [](auto acc, auto sq) { return acc + sq; },
    0.0
);  // Result: 27.0
```

## Related Operations

- [zip](zip.md) — Create pairs without custom function
- [apply](apply.md) — Transform single tuple
- [fold](fold.md) — Reduce results
- Composition: `foldl(zipwith(...), ...)` for reductions

