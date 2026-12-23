# Performance guide

## Constant evaluation and runtime optimization

A `constexpr` function can run at compile time when its inputs and the operations
it performs allow it. A `constexpr` initializer or `static_assert` requires a
constant expression. An ordinary call with runtime inputs still does work, and
the optimizer decides whether to inline it or eliminate intermediates.

```cpp
#include <supertuple/api.h>

namespace st = supertuple;

constexpr int sum_squares(int x, int y, int z) {
    auto squares = st::apply(st::tuple_t(x, y, z), [](int n) { return n * n; });
    return st::foldl(squares, [](int a, int b) { return a + b; });
}

static_assert(sum_squares(1, 2, 3) == 14);

int via_tuple(int x, int y, int z) {
    return sum_squares(x, y, z);
}

int direct(int x, int y, int z) {
    return x * x + y * y + z * z;
}
```

## Inspect generated code

Save the example as `squares.cpp`. From the checkout, compile with the same
compiler and flags used by your application. Alternatively, paste the example into
Compiler Explorer, replace the include with the contents of the packed header,
and select C++17 and `-O2`.

```sh
c++ --version
c++ -std=c++17 -O2 -Isrc -S squares.cpp -o squares.s
```

Compare `via_tuple` and `direct` for calls, loads and arithmetic. Runtime
parameters prevent the compiler from replacing the whole example with 14.
With GCC 15.2.0 targeting `x86_64-linux-gnu` at `-O2`, both functions used
three `imull` instructions, one `addl` and one `leal` for the arithmetic.
Neither called another function. Register choices and instruction order
differed. Results depend on compiler, flags and target architecture.

## Operation costs

These bounds count element operations for tuples of lengths `N` and `M`.
They assume constant-cost element access, construction, assignment and
callables. They describe the implementation before optimization.

| Operation | Work |
| --- | --- |
| `get`, `head`, `last` | O(1) access |
| `set` | One assignment |
| `apply`, `foreach`, `rforeach` | N calls |
| `foldl`, `foldr` | N calls with a base, N − 1 without |
| `scanl`, `scanr` | Linear calls, potentially quadratic element copies as each step rebuilds a growing tuple |
| `zip`, `zipwith` | O(min(N, M)) pairs or calls |
| `append`, `prepend`, `reverse`, `tail`, `init` | O(N) element constructions |
| `concat` | O(N + M) element constructions |
| `select` | O(K) for K selected indices |

Large tuples also increase template instantiation work. If only the final
accumulator matters, prefer a fold over a scan. If elements own buffers,
measure their copy and move costs with representative data. See
[ownership and references](tuples.md#ownership-and-references).

## Memory layout

SuperTuple stores elements in indexed base classes. Alignment, padding and
empty base optimization can affect object size. Compare `sizeof` and `alignof`
on the target platform. Matching sizes do not establish layout compatibility
with a struct or a contiguous array.

## Measuring runtime

Benchmark equivalent computations with the same inputs and optimization
flags. Consume the results so the optimizer keeps the work. Measure setup
separately, repeat the run, and report the compiler version, target CPU,
flags, tuple types and timing variation. Assembly inspection alone gives no
timing measurement.
