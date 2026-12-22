# Convert

Use `convert` when a destination type can be constructed from the entire tuple.
The destination selects the conversion. For a tuple containing `x` and `y`,
the result is initialized as `Point{x, y}`.

## Example

```cpp
#include <supertuple/api.h>

namespace st = supertuple;

struct Point {
    int x;
    int y;
};

int main() {
    constexpr auto coordinates = st::tuple_t(3, 4);
    constexpr Point point = st::convert(coordinates);
    static_assert(point.x == 3 && point.y == 4);
}
```

## Return type and lifetime

`convert(t)` returns a conversion object. Use it immediately with an explicit
destination type. Writing `auto result = st::convert(t)` stores the conversion
object, which can refer to the source tuple. The conversion operator is
rvalue-qualified. Normal list-initialization rules apply, including narrowing
checks.

To change each element independently, use [apply](apply.md) as above.
To pass elements to a factory function, use [forward](forward.md).
For `std::tuple` conversions see [interoperability](../interop.md).
