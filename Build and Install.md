# Build and Install

## Dependencies

- [CMake](https://cmake.org/)
- [Doxygen](https://www.doxygen.nl/index.html)

## Build

This project uses [CMake](https://cmake.org/) to generate the build files.

### Release
```shell
cmake -B ./build -DCMAKE_BUILD_TYPE=Release
cmake --build ./build --config Release
```

### Debug
```shell
cmake -B ./build -DCMAKE_BUILD_TYPE=Debug
cmake --build ./build --config Debug
```

## Tests

Tests can only be executed under a "Debug" build.

```shell
ctest --test-dir ./build
```

## Install

Installs the static library and headers to your machine.

```shell
cmake --install ./build
```