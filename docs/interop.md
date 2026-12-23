# Migrating from `std::tuple`

Keep `std::tuple` at an existing API boundary and convert only where you
need SuperTuple operations. Short examples use `<supertuple/api.h>`, `<tuple>` and `namespace st = supertuple;`.

| Standard C++ | SuperTuple | Usage |
| --- | --- | --- |
| `std::tuple` | `st::tuple_t` | Heterogeneous values and structured bindings |
| `std::pair` | `st::pair_t` | Use `get<0>` and `get<1>` for field access |
| `std::get<I>(t)` | `st::get<I>(t)` | Both also support a unique type |
| `std::tie(x, y)` | `st::tie(x, y)` | Both bind references. SuperTuple also unpacks a single C array. |
| `std::tuple_cat(a, b)` | `st::concat(a, b)` | Join the elements in order |
| `std::apply(f, t)` | `st::forward(t, f)` | One call with unpacked arguments |

## Mapping versus unpacking

`st::apply` calls a function once per element. `st::forward` calls it once
for the entire tuple. For owned elements of an lvalue, `forward` passes
const references. Use `foreach` for in-place edits.

```cpp
#include <supertuple/api.h>
#include <tuple>

namespace st = supertuple;

int main() {
    constexpr auto source = std::tuple(3, 4);
    constexpr auto t = st::from_std(source);
    constexpr auto squares = st::apply(t, [](int x) { return x * x; });
    constexpr auto add = [](int a, int b) { return a + b; };
    static_assert(st::forward(squares, add) == 25);
    static_assert(std::apply(add, st::to_std(squares)) == 25);
}
```

## Converting to std::tuple

### `to_std` Function

Convert a SuperTuple `tuple_t` to a standard C++ `std::tuple`:

```cpp
template <typename ...T>
constexpr decltype(auto) to_std(const tuple_t<T...>& t);

template <typename ...T>
constexpr decltype(auto) to_std(tuple_t<T...>&& t);
```

**When to use:**
- Passing SuperTuples to standard library functions
- Interfacing with APIs expecting `std::tuple`
- Using `std::apply`, `std::get`, etc.
- Interoperating with third-party libraries

### Basic Example

```cpp
#include <supertuple/api.h>
#include <iostream>
#include <string>

namespace st = supertuple;

int main() {
    // Create a SuperTuple
    auto super = st::tuple_t(42, 3.14, std::string("hello"));

    // Convert to std::tuple
    auto standard = st::to_std(super);

    // Use standard library functions
    std::cout << std::get<0>(standard) << "\n";  // 42
    std::cout << std::get<1>(standard) << "\n";  // 3.14
    std::cout << std::get<2>(standard) << "\n";  // hello
}
```

### Using with std::apply

```cpp
auto super = st::tuple_t(1, 2, 3, 4);
auto standard = st::to_std(super);

// Unpack tuple elements as function arguments
auto sum = std::apply([](auto... args) {
    return (args + ... + 0);
}, standard);  // 10
```

### Move Semantics

```cpp
// Efficient transfer of ownership
auto temp_std = st::to_std(st::tuple_t(1, 2, 3));
// Elements are moved if applicable, not copied
```

---

## Converting from std::tuple

### `from_std` Function

Convert a standard C++ `std::tuple` to a SuperTuple:

```cpp
template <typename ...T>
constexpr decltype(auto) from_std(const std::tuple<T...>& t);

template <typename ...T>
constexpr decltype(auto) from_std(std::tuple<T...>&& t);
```

**When to use:**
- Converting results from standard library functions
- Importing tuples from third-party libraries
- Applying SuperTuple operations to existing `std::tuple` data
- Gradual migration from `std::tuple` to SuperTuple

### Basic Example

```cpp
#include <supertuple/api.h>
#include <string>

namespace st = supertuple;

// Function returning standard tuple (e.g., from external library)
std::tuple<int, double, std::string> fetch_data() {
    return {42, 3.14, "data"};
}

int main() {
    // Get std::tuple from external source
    auto std_tuple_instance = fetch_data();

    // Convert to SuperTuple
    auto super = st::from_std(std_tuple_instance);

    // Now apply SuperTuple operations
    auto transformed = st::apply(super, [](auto x) {
        // Process elements
        return x;
    });
}
```

### Applying Operations

```cpp
// Convert and use functional operations
auto std_values = std::tuple(1.0, 2.0, 3.0);
auto super = st::from_std(std_values);

auto add = [](auto x, auto y) { return x + y; };

// Sum using fold
auto sum = st::foldl(super, add, 0.0);  // 6.0

// Transform
auto doubled = st::apply(super, [](auto x) { return x * 2; });
// (2.0, 4.0, 6.0)
```

### Move Semantics

```cpp
// Convert temporary elegantly
auto super = st::from_std(std::tuple(1, 2, 3, 4));
// Elements are moved if applicable
```

---

## Type preservation and cost

Conversions construct a new tuple with the original declared element types.
Owned values can be copied from lvalues or moved from rvalues. Copying a
`std::string` can allocate. If an API accepts unpacked arguments, consider
`forward` to avoid building a second tuple.

Reference elements remain references, so the original objects must outlive
their use through either tuple.

```cpp
#include <supertuple/api.h>
#include <cassert>
#include <tuple>
#include <type_traits>

int main() {
    int count = 3;
    auto refs = supertuple::from_std(std::tie(count));
    auto result = supertuple::to_std(refs);
    static_assert(std::is_same_v<decltype(result), std::tuple<int&>>);
    std::get<0>(result) = 4;
    assert(count == 4);
}
```

See [ownership and references](tuples.md#ownership-and-references) and
[performance](performance.md).
