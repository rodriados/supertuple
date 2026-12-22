# SuperTuple Documentation

Start with [installation](installation.md) and the [usage guide](usage.md).
If you already use `std::tuple`, see [migrating to SuperTuple](interop.md).

## Guides

- [Tuple types and ownership](tuples.md) covers deduction, references, lifetimes and structured bindings.
- [Examples](examples.md) show folds, scans and geometry calculations.
- [Advanced topics](advanced.md) covers generic callables, constant evaluation and CUDA.
- [Performance](performance.md) explains operation costs and how to inspect generated code.

## Reference

- [API reference](api.md) gives call forms and return values.
- [Operations by task](operations/README.md) links to examples for each function.
- [Contributing](../CONTRIBUTING.md) explains how to build and test changes.

## Example

```cpp
#include <supertuple/api.h>

namespace st = supertuple;

int main() {
    // Create a tuple
    auto numbers = st::tuple_t(1, 2, 3, 4, 5);

    // Define operations
    auto add = [](auto x, auto y) { return x + y; };
    auto square = [](auto x) { return x * x; };

    // Functional operations
    auto sums = st::foldl(numbers, add, 0);             // 15
    auto squares = st::apply(numbers, square);          // (1, 4, 9, 16, 25)

    // Combine tuples
    auto total = st::zipwith(numbers, squares, add);    // (2, 6, 12, 20, 30)

    return sums == 15 && total == st::tuple_t(2, 6, 12, 20, 30) ? 0 : 1;
}
```

## License

SuperTuple is licensed under the MIT License. See the main [LICENSE](../LICENSE) file for details.

## Support

- **Issues**: [GitHub Issues](https://github.com/rodriados/supertuple/issues)
- **Contributing**: See [Contributing](../CONTRIBUTING.md) for guidelines

---

For the latest information, visit the [SuperTuple GitHub repository](https://github.com/rodriados/supertuple).
