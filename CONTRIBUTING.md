# Contributing

We welcome contributions to SuperTuple! This document provides guidelines for contributing
to the project.

## Development Setup

### Prerequisites

- C++17 compatible compiler (GCC 7+, Clang 5+, MSVC 2017+)
- CMake 3.24+
- Python 3.9+ for packing the single header
- Git and network access for the initial Catch2 download

### Building from Source

```bash
# Clone the repository
git clone https://github.com/rodriados/supertuple.git
cd supertuple

# Create build directory
mkdir build && cd build

# Configure with CMake
cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON

# Build
make

# Run tests
ctest
```

### Development Build

To switch to a debug build, run this from the build directory.

```bash
cmake .. -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=ON
```

`BUILD_TESTING=ON` enables tests in both Release and Debug builds. By default,
test builds also enable additional warnings and treat warnings as errors.

## Code Style

### C++ Standards

- Use C++17 features
- Follow the existing code style in the project
- Use `constexpr` wherever possible
- Prefer template metaprogramming over runtime computation
- Use descriptive variable and function names

### Naming Conventions

- Use `snake_case` for types and functions: `tuple_t`, `to_std`
- Template parameters: Single uppercase letters: `T`, `U`, `F`
- Constants: `SCREAMING_SNAKE_CASE` with `SUPERTUPLE_` prefix

### Code Organization

- Keep implementation in `.hpp` files in appropriate subdirectories
- Use the `supertuple` namespace only when needed
- Group related functionality in operation subdirectories
- Include necessary headers with full paths

## Testing

### Running Tests

```bash
# From build directory
ctest

# Or run specific test
ctest -R "test_name"

# Run with verbose output
ctest -V
```

### Writing Tests

Tests use [Catch2](https://github.com/catchorg/Catch2) framework. Add tests in the
`test/` directory:

```cpp
#include <supertuple/api.h>
#include <catch2/catch_test_macros.hpp>

namespace st = supertuple;

TEST_CASE("reverse preserves element values", "[reverse]") {
    auto tuple = st::tuple_t(1, 2, 3);

    SECTION("basic functionality") {
        auto result = st::reverse(tuple);
        REQUIRE(result == st::tuple_t(3, 2, 1));
    }

    SECTION("edge cases") {
        constexpr auto single = st::tuple_t(42);
        STATIC_REQUIRE(st::reverse(single) == single);
    }
}
```

### Test Coverage

- Test all public APIs
- Include edge cases (empty tuples, single elements, etc.)
- Test `constexpr` evaluation where applicable
- Verify compile-time and runtime behavior

## Documentation

### Code Documentation

- Use Doxygen-style comments for public APIs
- Document template parameters
- Add brief function descriptions

### Example

```cpp
/**
 * Performs a left-fold reduction over a tuple.
 * @tparam F The functor type to fold the tuple with.
 * @tparam B The fold operation base type.
 * @tparam I The tuple sequence indices.
 * @tparam T The tuple's element members types.
 * @param t The tuple to fold.
 * @param lambda The functor used to fold the tuple with.
 * @param base The folding base value.
 * @return The fold resulting value.
 */
template <typename F, typename B, id_t ...I, typename ...T>
SUPERTUPLE_CUDA_CONSTEXPR decltype(auto) foldl(
    const detail::tuple_t<detail::id_sequence_t<I...>, T...>& t
  , F&& lambda, B&& base
);
```

## Pull Request Process

1. **Fork** the repository
2. **Create a feature branch** from `master`
3. **Make your changes** following the guidelines above
4. **Add tests** for new functionality
5. **Update documentation** if needed
6. **Ensure all tests pass**
7. **Submit a pull request** with a clear description

### Pull Request Guidelines

- Use a descriptive title
- Reference any related issues
- Provide a clear description of changes
- Include tests and documentation updates
- Keep changes focused and atomic

### Commit Messages

- Use clear, descriptive commit messages
- Start with a verb (Add, Fix, Update, etc.)
- Keep the first line under 50 characters
- Provide additional context in the body if needed

## Issue Reporting

### Bug Reports

When reporting bugs, please include:

- SuperTuple version
- Compiler and version
- Operating system
- Minimal code example that reproduces the issue
- Expected vs. actual behavior
- Any error messages

### Feature Requests

For feature requests:

- Clearly describe the proposed feature
- Explain the use case and motivation
- Provide examples of how it would be used
- Consider backward compatibility

## Project Structure

```
supertuple/
├── src/supertuple/          # Source code
│   ├── api.h                # Main API header
│   ├── tuple.hpp            # Core tuple implementation
│   ├── operation/           # Operation implementations
│   └── detail/              # Internal utilities
├── test/                    # Test files
├── examples/                # Example usage
├── cmake/                   # CMake configuration
├── support/                 # Build utilities
└── docs/                    # Documentation
```

## Performance Considerations

- Preserve constant evaluation where supported and measure runtime costs
- Avoid unnecessary copies
- Use perfect forwarding where appropriate
- Consider compile-time evaluation opportunities

## License

By contributing to SuperTuple, you agree that your contributions will be licensed
under the [MIT License](LICENSE).

## Getting Help

- Check existing issues and documentation
- Ask questions in GitHub discussions
- Review the examples and tests for usage patterns

Thank you for contributing to SuperTuple!
