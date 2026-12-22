# Tuple Types Guide

Examples use `<supertuple/api.h>` and `namespace st = supertuple;`.
Include `<cassert>` for the runtime assertions.

## Core Tuple Types

SuperTuple provides three main tuple type abstractions:

### 1. `tuple_t<T...>` — Heterogeneous Tuples

A general-purpose tuple that can hold elements of different types.

```cpp
auto mixed = st::tuple_t(1, 3.14, "hello", true);
// tuple_t<int, double, const char*, bool>
```

**Characteristics:**
- Store elements of any types in a fixed-size collection
- Each element type is part of the type signature
- Access by index or by unique type
- Most flexible tuple type

**When to use:**
- Grouping heterogeneous data (e.g., configuration, return values)
- When elements have distinct types
- Building type-safe data structures
- Compile-time polymorphism

**Example:**
```cpp
auto config = st::tuple_t("app_name", 8080, true);

auto app_name = st::get<0>(config);  // By index
auto port = st::get<int>(config);    // By type (unique)
```

---

### 2. `ntuple_t<T, N>` — Homogeneous Tuples

A tuple containing exactly `N` elements of the same type `T`. Useful for fixed-size numeric collections.

```cpp
auto point_3d = st::ntuple_t(1.0, 2.0, 3.0);
// ntuple_t<double, 3>
```

**Characteristics:**
- All elements have the same type
- Fixed size known at compile time
- Similar to `std::array<T, N>` but with functional operations

**When to use:**
- Fixed-size numeric vectors/points
- Coordinates in N-dimensional space
- Homogeneous collections where type uniformity is desired
- Geometry, signal processing, physics calculations

**Example:**
```cpp
namespace st = supertuple;

auto point_2d = st::ntuple_t(3.0, 4.0);
auto point_3d = st::ntuple_t(1.0, 2.0, 3.0);

auto scaled = st::apply(point_2d, [](auto x) { return x * 2.0; });
```

---

### 3. `pair_t<T, U>` — Binary Tuples

A specialized tuple containing exactly two elements of types `T` and `U`. Often used as the pairing result from `zip` operations.

```cpp
auto coord = st::pair_t(42, 3.14);
// pair_t<int, double>
```

**Characteristics:**
- Exactly 2 elements
- Lightweight container for dual values
- Inherits from `tuple_t<T, U>`

**When to use:**
- Pairing two values (result of `zip` operations)
- Key-value associations
- Coordinates or dual measurements
- Result of binary operations

**Example:**
```cpp
auto coord = st::pair_t(42, 3.14);
auto [x, y] = coord;
```

---

## Structured Bindings (C++17)

All tuple types support C++17 structured bindings for convenient decomposition:

```cpp
#include <supertuple/api.h>

namespace st = supertuple;

// Heterogeneous tuple
auto config = st::tuple_t(42, "app", 3.14);
auto [code, name, version] = config;

// Homogeneous tuple
auto point = st::ntuple_t(1.0, 2.0, 3.0);
auto [x, y, z] = point;

// Pair
auto coord = st::pair_t(10, 20);
auto [a, b] = coord;
```

This enables natural variable extraction while maintaining type safety.

---

## Tuple Construction Patterns

### Default Construction

```cpp
// Empty tuple
auto empty = st::tuple_t<>();

// With default-constructible elements (default initialized)
auto defaults = st::ntuple_t<int, 3>();  // (0, 0, 0)
```

### Value Initialization

```cpp
// Heterogeneous
auto mixed = st::tuple_t(1, 2.5, "hello");

// Homogeneous
auto point = st::ntuple_t(1.0, 2.0, 3.0);

// Pair
auto pair = st::pair_t(42, "value");
```

### From References (tie)

```cpp
int x = 10, y = 20;
auto refs = st::tie(x, y);  // References to x and y

// Modifications through refs affect original variables
st::set<0>(refs, 100);
assert(x == 100);
```

### From C-Style Arrays

```cpp
double arr[3] = {1.0, 2.0, 3.0};
auto tuple = st::tie(arr);  // References to array elements
```

---

## Type Conversion & Casting

Converting between tuple types:

```cpp
// Via apply: ntuple_t to tuple_t with type change
auto ints = st::ntuple_t(1, 2, 3);
auto doubles = st::apply(ints, [](auto x) { return (double) x; });
// tuple_t<double, double, double>
```

---

## Element Access Patterns

### By Index

```cpp
auto tuple = st::tuple_t(1, 2.5, "hello");

auto first = st::get<0>(tuple);   // 1 (int)
auto second = st::get<1>(tuple);  // 2.5 (double)
auto third = st::get<2>(tuple);   // "hello" (const char*)
```

**Best for:** Position-based access, loops over indices, structured operations.

### By Type (Unique Types Only)

```cpp
auto config = st::tuple_t(42, "app", 3.14);

auto port = st::get<int>(config);        // 42 (if int is unique)
auto name = st::get<const char*>(config);  // "app"
auto version = st::get<double>(config);   // 3.14
```

**Best for:** Type-safe semantic access, self-documenting code.

**⚠ Important:** Type-based access requires the requested type to appear exactly once. Use index-based access if types repeat:

```cpp
// This won't compile - two ints!
auto tuple = st::tuple_t(1, 2.5, 3);
// auto x = st::get<int>(tuple);  // Ambiguous!

// Use indices instead
auto first_int = st::get<0>(tuple);   // 1
auto second_int = st::get<2>(tuple);  // 3
```

### Structured Bindings

```cpp
auto point = st::ntuple_t(1, 2, 3);
auto [x, y, z] = point;
```

---

## Ownership and references

Class template argument deduction for `tuple_t(x)` takes the element type by
value. An lvalue `int` gives `tuple_t<int>`. An array such as a string literal
decays to a pointer, so use `std::string` if you need an owned string.

| Expression | Effect for an lvalue `int x` and an owning tuple `t` |
| --- | --- |
| `st::tuple_t(x)` | Copies the value |
| `st::tie(x)` or `st::tuple_t<int&>(x)` | Refers to `x` |
| `auto n = st::get<0>(t)` | Copies the first element |
| `auto& n = st::get<0>(t)` | Aliases the element, respecting constness |
| `st::set<0>(t, x)` | Assigns into the first element and returns `void` |
| `st::append(t, x)` | Copies existing values and stores `x` as an `int&` |
| `st::prepend(std::move(t), int{x})` | Can move existing values and stores a new `int` by value |

`append` and `prepend` deduce the added element from a forwarding reference.
Use a value expression when the result needs to outlive the variable.

```cpp
#include <supertuple/api.h>
#include <cassert>
#include <type_traits>

namespace st = supertuple;

int main() {
    int x = 7;
    auto owned = st::tuple_t(x);
    auto refs = st::tie(x);
    auto extended = st::append(owned, x);
    static_assert(std::is_same_v<decltype(extended), st::tuple_t<int, int&>>);

    st::set<0>(refs, 9);
    assert(st::get<0>(owned) == 7);
    assert(st::get<1>(extended) == 9);
    auto& alias = st::get<0>(refs);
    alias = 12;
    assert(x == 12);
}
```

Copying a reference tuple keeps the aliases. A const tuple of references
can still refer to mutable objects. Avoid returning `tie(local)` or
`append(t, local)` from a function when `local` will be destroyed on return.
Likewise, a reference obtained from `get` on a temporary owning tuple can
dangle at the end of the statement. Copy or move the value out instead.

## Memory layout

`ntuple_t` has a fixed element count but uses tuple storage. Use an array
when you need contiguous elements for pointer arithmetic. See
[layout and performance](performance.md#memory-layout).

## Compile-time introspection

```cpp
#include <supertuple/api.h>
#include <tuple>
#include <type_traits>

using Config = supertuple::tuple_t<int, bool>;
static_assert(Config::count == 2);
static_assert(std::tuple_size_v<Config> == 2);
static_assert(std::is_same_v<std::tuple_element_t<1, Config>, bool>);
```

See the [API reference](api.md) and [operation examples](operations/README.md).
