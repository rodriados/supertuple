# Installation

Use a C++17 compiler. Choose the include that matches your distribution.

## Single header

Download [supertuple.h](https://github.com/rodriados/supertuple/releases/latest/download/supertuple.h)
and place it next to `test.cpp`. Save this program as `test.cpp`.

```cpp
#include "supertuple.h"

int main() {
    constexpr auto t = supertuple::tuple_t(1, 2, 3);
    static_assert(supertuple::get<1>(t) == 2);
}
```

```sh
c++ -std=c++17 test.cpp -o test
./test
```

## CMake integration

For a project using CMake 3.24 or newer, put this `CMakeLists.txt` next to
`test.cpp`. The release tag pins the dependency to a specific version.

```cmake
cmake_minimum_required(VERSION 3.24)
project(TupleExample LANGUAGES CXX)

include(FetchContent)
FetchContent_Declare(
  SuperTuple
  GIT_REPOSITORY https://github.com/rodriados/supertuple.git
  GIT_TAG v1.2.0
)
FetchContent_MakeAvailable(SuperTuple)

add_executable(example test.cpp)
target_link_libraries(example PRIVATE SuperTuple::SuperTuple)
```

Use this `test.cpp`. The interface target supplies the include path and C++17
requirement.

```cpp
#include <supertuple/api.h>

int main() {
    constexpr auto t = supertuple::tuple_t(1, 2, 3);
    static_assert(supertuple::get<1>(t) == 2);
}
```

```sh
cmake -S . -B build
cmake --build build
./build/example
```

### Using a local installation

From a SuperTuple checkout with Python 3 available, install into a local prefix.

```sh
cmake -S . -B build -DCMAKE_INSTALL_PREFIX="$HOME/.local"
cmake --install build
```

In the consumer project, replace the entire `FetchContent` section with
`find_package(SuperTuple CONFIG REQUIRED)`. Configure with
`-DCMAKE_PREFIX_PATH="$HOME/.local"` and build as above.

For a quick check directly from a checkout, compile the second program with
`c++ -std=c++17 -Isrc test.cpp -o test` from the repository root.
See [Contributing](../CONTRIBUTING.md) to run the library tests.
