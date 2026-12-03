# Building

CMake 3.15 or newer is the supported build system. The plain `Makefile` is kept as a convenience
for POSIX hosts.

## Basic build

```
cmake -S . -B build
cmake --build build --parallel
ctest --test-dir build --output-on-failure
cmake --install build --prefix /usr/local
```

This produces the two libraries (`heatshrink_static` and `heatshrink_dynamic`), the `heatshrink`
command-line tool, the three test executables, and installs the headers, the libraries, the CLI and
the CMake package.

## Options

| Option | Default | Meaning |
|---|---|---|
| `HEATSHRINK_BUILD_CLI` | `ON` | build the `heatshrink` command line tool |
| `HEATSHRINK_BUILD_TESTS` | `ON` | build the test suite (CTest) |
| `HEATSHRINK_USE_INDEX` | `ON` | use the search index (faster, more RAM) |
| `HEATSHRINK_HASH_BITS` | `9` | two-byte search chains: hash bits (0 = original one-byte chains, 1 KB less stack) |
| `HEATSHRINK_WERROR` | `OFF` | treat warnings as errors |
| `BUILD_SHARED_LIBS` | `OFF` | build `.so` / `.dylib` / `.dll` instead of static libraries |

Two libraries are always built:

* `heatshrink_static` — `HEATSHRINK_DYNAMIC_ALLOC=0`, configured at compile time by
  `heatshrink_config.h` (sizes fixed, no `malloc`).
* `heatshrink_dynamic` — `HEATSHRINK_DYNAMIC_ALLOC=1`, sizes chosen at runtime by
  `heatshrink_encoder_alloc()` / `heatshrink_decoder_alloc()`.

On Windows, `CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS` is enabled so a shared build
(`-DBUILD_SHARED_LIBS=ON`) produces a usable DLL.

## Consuming the installed package

```cmake
find_package(heatshrink 0.7 CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE heatshrink::heatshrink)          # dynamic
# target_link_libraries(my_app PRIVATE heatshrink::heatshrink_static) # no malloc
```

## Cross compiling

```sh
# Windows x86 with MinGW-w64
cmake -S . -B build-win32 \
    -DCMAKE_SYSTEM_NAME=Windows \
    -DCMAKE_C_COMPILER=i686-w64-mingw32-gcc

# Linux ARM64
cmake -S . -B build-arm64 \
    -DCMAKE_SYSTEM_NAME=Linux \
    -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc
```

To run the test suite on a cross build, point CMake at an emulator:

```sh
cmake -S . -B build-arm64 \
    -DCMAKE_SYSTEM_NAME=Linux \
    -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc \
    "-DCMAKE_CROSSCOMPILING_EMULATOR=qemu-aarch64;-L;/usr/aarch64-linux-gnu"
cmake --build build-arm64 --parallel
ctest --test-dir build-arm64
```

## MSVC

```
cmake -S . -B build -A Win32        # or -A x64
cmake --build build --config Release --parallel
ctest --test-dir build -C Release
```

MSVC 2017 (v141) or newer; the C99 constructs used by the library and the tool are supported there.
Windows 7 SP1 is the minimum OS.

## Release artifacts

`./make-release.sh` (from a clean tree) produces `dist/heatshrink-ex-<version>.tar.gz`,
`-vendor.tar.gz` (the six library files flat, for vendoring), `-win32.zip` / `-win64.zip` when the
MinGW-w64 compilers are installed, and a `SHA256SUMS` file. See [Installing](Installing) for what
each archive contains.
