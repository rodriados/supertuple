# Working on SuperTuple

SuperTuple is a header-only C++17 library for Haskell-inspired operations on
heterogeneous tuples. Consumers include `<supertuple/api.h>` and can link the
CMake interface target `SuperTuple::SuperTuple`.

## Find the implementation

Start in `src/supertuple/`.

- `api.h` exposes the public headers and is the entry point for the single-header release.
- `tuple.hpp` defines `tuple_t`, homogeneous `ntuple_t`, `pair_t`, and the standard
  tuple traits used by structured bindings. Each element lives in an indexed
  `node_t` base of `detail::tuple_t`. See `detail/node.hpp` and `detail/tuple.hpp`
  for storage and `detail/utility.hpp` for index sequences.
- `operation/` groups related functions by header. In this API, `apply` maps a
  callable over elements and `forward` unpacks the tuple into one call.
- `cast.hpp` handles `to_std` and `from_std` for interoperability with `std::tuple`.
- `environment.h` defines namespace and compiler macros. CMake reads the
  release version from `version.h`.

## Change an operation

1. Follow a similar header and test, such as `operation/append.hpp` and
   `test/operation/append.cpp`. Use `#pragma once`, direct `<supertuple/...>`
   includes, and `inline namespace operation` inside `SUPERTUPLE_BEGIN_NAMESPACE`
   and `SUPERTUPLE_END_NAMESPACE`. Include new public headers in `api.h`.
2. Keep C++17 compatibility. Match the surrounding `SUPERTUPLE_CUDA_CONSTEXPR`
   or `SUPERTUPLE_CONSTEXPR` annotations. Check overloads for const lvalues,
   rvalues, and reference elements. Preserve intended ownership and forwarding
   when expanding an index sequence.
3. Add Catch2 cases under `test/operation/`. CMake discovers `test/**/*.cpp`
   recursively. Use `STATIC_REQUIRE` for constant expressions and result types,
   and `REQUIRE` for runtime behavior. Cover empty and single-element tuples
   where supported, plus moves or aliasing when relevant.
4. Document public signatures with Doxygen comments. Update the relevant
   `docs/operations/<name>.md` page, the index in `docs/operations/README.md`
   and the call forms in `docs/api.md`. Keep the old `docs/operations.md` link
   pointing to the index. See `CONTRIBUTING.md` for style and submission guidance.

## Build and test

Run from the repository root with CMake 3.24+, Python 3, and a C++17 compiler.
The first test configuration fetches Catch2 from GitHub via `cmake/FindCatch2.cmake`.

```sh
cmake -S . -B build-check -DBUILD_TESTING=ON
cmake --build build-check --parallel
ctest --test-dir build-check --output-on-failure
```

Set `BUILD_TESTING=ON` explicitly. A fresh default configuration can build
successfully with no tests, even with `SUPERTUPLE_DEVELOPMENT_BUILD=ON`.
Test builds enable warnings as errors by default. To focus on a test name,
use `ctest --test-dir build-check -R append --output-on-failure`. CI runs
GCC and Clang with Ninja. Use separate build directories when switching compilers.

## Verify the single-header release

After changing header dependencies or packaging, run the following in the
configured build tree from the repository root.

```sh
cmake --build build-check --target SuperTuplePackSourceCode
printf '%s\n' '#include "supertuple.h"' \
  'static_assert(supertuple::get<0>(supertuple::tuple_t(42)) == 42);' |
  c++ -std=c++17 -Ibuild-check -x c++ -fsyntax-only -
```

`support/pack.py` follows includes from the entry point in `.packconfig`.
Edit the source headers and regenerate `build-check/supertuple.h`. Keep
generated files out of commits.
