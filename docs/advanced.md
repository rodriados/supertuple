# Advanced Topics

Short examples assume `<supertuple/api.h>`, `<string>`, `<utility>`,
`<vector>` and `namespace st = supertuple;`.

## Table of Contents

1. [Compile-Time Computing](#compile-time-computing)
2. [Type-Safe Guarantees](#type-safe-guarantees)
3. [CUDA Support](#cuda-support)
4. [Custom Functors](#custom-functors)
5. [Composition Patterns](#composition-patterns)
6. [Template Metaprogramming](#template-metaprogramming)

---

## Compile-Time Computing

Many operations support constant evaluation. The mutating `set` and ordered
iteration functions `foreach` and `rforeach` are runtime operations.

### Static Computation Example

```cpp
#include <supertuple/api.h>

constexpr auto compute() {
    namespace st = supertuple;

    // All operations happen at compile time
    auto numbers = st::tuple_t(1, 2, 3, 4, 5);

    auto sum = st::foldl(
        numbers,
        [](auto acc, auto x) { return acc + x; },
        0
    );

    return sum;  // Computed at compile time
}

static_assert(compute() == 15);  // Verified at compile time
```

### C++17 limitations

All steps of a constant expression must support constant evaluation, including
the callable. For a vector length, compute the squared length at compile time
and call `std::sqrt` at runtime. C++17 does not require `std::sqrt` or
`std::pow` to be `constexpr`.

## Type-Safe Guarantees

### Compile-Time Index Checking

```cpp
auto tuple = st::tuple_t(1, 2, 3);

// Valid indices
auto elem0 = st::get<0>(tuple);  // ✓ Compiles

// Invalid indices cause compile-time error
// auto elem5 = st::get<5>(tuple);  // ✗ Compile error

// More readable with index_sequence
auto selected = st::select(tuple, std::index_sequence<0, 2>{});  // ✓ OK
```

### Type Uniqueness

SuperTuple enforces unique type access:

```cpp
auto tuple = st::tuple_t(1, 2.5, "hello");

auto num = st::get<int>(tuple);        // ✓ Unique type
auto flt = st::get<double>(tuple);     // ✓ Unique type
auto str = st::get<const char*>(tuple); // ✓ Unique type

// Non-unique types require index access:
auto multi = st::tuple_t(1, 2, 3.0);

// auto x = st::get<int>(multi);  // ✗ Ambiguous!
auto x = st::get<0>(multi);        // ✓ Use index instead
auto y = st::get<1>(multi);
```

### Move Semantics & Perfect Forwarding

Moving the input to `append` lets the result take ownership of its elements.

```cpp
auto expensive = st::tuple_t(std::string("large"), std::vector<int>{1,2,3});

// Moves are efficient
auto moved = st::append(std::move(expensive), 42);

// Copies only when necessary
auto original = st::tuple_t(std::string("data"));
auto copied = st::append(original, 42);  // Copies into new tuple
```

---

## CUDA Support

`SUPERTUPLE_CUDA_CONSTEXPR` marks functions for host and device use under
NVCC. Device code also requires device-compatible element types and callables.
Compile the following kernel examples with NVCC.

### Basic CUDA Usage

```cuda
#include <supertuple/api.h>

namespace st = supertuple;

// Device-side computation
__global__ void kernel(double* result) {
    if (blockIdx.x == 0 && threadIdx.x == 0) {
        // Tuple operations work in device code
        auto point = st::ntuple_t<double, 3>(1.0, 2.0, 3.0);

        auto squared = st::apply(point, [](auto x) { return x * x; });

        auto sum_sq = st::foldl(
            squared,
            [](auto acc, auto x) { return acc + x; },
            0.0
        );

        result[0] = sum_sq;  // 14.0
    }
}
```

### Pairwise products

Each thread writes one product. A dot product also needs a reduction over
the output array.

```cuda
__global__ void products(
    const double* x, const double* y,
    int size, double* result
) {
    namespace st = supertuple;

    int tid = blockIdx.x * blockDim.x + threadIdx.x;

    if (tid < size) {
        // Each thread loads its pair of values
        auto pair = st::pair_t(x[tid], y[tid]);

        // Compute product
        double product = st::forward(
            pair,
            [](double a, double b) { return a * b; }
        );

        result[tid] = product;
    }
}
```

---

## Custom Functors

A templated call operator lets a single functor accept different pairs of
element types. In C++17, declare the template parameters explicitly or
use a generic lambda.

```cpp
#include <supertuple/api.h>

struct Add {
    template <typename A, typename B>
    constexpr auto operator()(A a, B b) const {
        return a + b;
    }
};

constexpr auto values = supertuple::tuple_t(1, 2.5, 3);
static_assert(supertuple::foldl(values, Add{}, 0) == 6.5);
```

## Composition Patterns

A dot product multiplies corresponding entries, then sums the products.
Here the shared dimension `N` prevents accidental truncation when the input
lengths differ. In general, `zipwith` stops at the shorter input.

```cpp
#include <supertuple/api.h>
#include <cstddef>

namespace st = supertuple;

template <std::size_t N>
constexpr double dot(const st::ntuple_t<double, N>& a,
                     const st::ntuple_t<double, N>& b) {
    auto products = st::zipwith(a, b, [](double x, double y) { return x * y; });
    return st::foldl(products, [](double acc, double x) { return acc + x; }, 0.0);
}

constexpr auto a = st::ntuple_t(1.0, 2.0, 3.0);
constexpr auto b = st::ntuple_t(4.0, 5.0, 6.0);
static_assert(dot(a, b) == 32.0);
```

## Template Metaprogramming

`apply` instantiates a generic lambda separately for each argument type.
Use `if constexpr` to select the transformation at compile time.

```cpp
#include <supertuple/api.h>
#include <type_traits>

namespace st = supertuple;

constexpr auto mixed = st::tuple_t(2, 2.5, true);
constexpr auto result = st::apply(mixed, [](auto x) {
    if constexpr (std::is_floating_point_v<decltype(x)>) {
        return x * 2;
    } else {
        return x;
    }
});
static_assert(result == st::tuple_t(2, 5.0, true));
```

See [tuple traits](tuples.md#compile-time-introspection), the
[examples](examples.md) and the [performance guide](performance.md).
