# Installing

## What a release contains

Every release on the [releases page](https://github.com/YadeWira/heatshrink-ex/releases) attaches:

| Asset | Contents |
|---|---|
| `heatshrink-ex-<version>.tar.gz` | The complete source tree at the tag (`git archive`) |
| `heatshrink-ex-<version>-vendor.tar.gz` | The six library files flat in `hs/`, for copying into another project |
| `heatshrink-ex-<version>-win32.zip` | `heatshrink.exe` (x86), `LICENSE`, `README.md`, `CHANGELOG.md` |
| `heatshrink-ex-<version>-win64.zip` | The same for x86_64 |
| `SHA256SUMS` | One line per asset |

There is no installer and no runtime dependency: the executable is static with respect to the
project and needs only the C runtime of the system (on Windows, `msvcrt`).

Verify the download before using it:

```sh
sha256sum -c SHA256SUMS          # GNU coreutils
shasum -a 256 -c SHA256SUMS      # macOS
```

## From source

CMake 3.15 or newer and a C99 compiler are all that is needed:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build
cmake --install build --prefix /usr/local
```

The install step places `heatshrink` (the CLI), the two libraries, the headers and the CMake package
(`heatshrinkConfig.cmake`), so `find_package(heatshrink CONFIG)` works against the prefix.

To consume it from CMake:

```cmake
find_package(heatshrink 0.7 CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE heatshrink::heatshrink)          # dynamic allocation
# target_link_libraries(my_app PRIVATE heatshrink::heatshrink_static) # no malloc
```

## Windows

Use `heatshrink-ex-<version>-win32.zip` or `-win64.zip`; unzip and run `heatshrink.exe`. The
binaries are built with MinGW-w64, use the system `msvcrt`, and run on Windows 7 SP1 or newer
(Windows XP SP3 x86 also runs the 32-bit build, but it is not a supported target). Standard input
and output are switched to binary mode, so `type file | heatshrink -e > out` does not corrupt data.

Non-ASCII file names are limited by the ANSI code page; pipe the data or use the library with your
own file handling if you need Unicode paths.

## macOS

The release builds macOS arm64 only (Apple Silicon). The archive is not notarized, so Gatekeeper
may quarantine the extracted binary:

```sh
xattr -dr com.apple.quarantine heatshrink
```

Intel Macs are not in the supported matrix; the code is plain C99 and may build, but it is not
tested.

## Cross-compiled builds

A cross build is a normal CMake build with a compiler and `CMAKE_SYSTEM_NAME`; see
[Building](Building). To run the test suite under an emulator, pass
`-DCMAKE_CROSSCOMPILING_EMULATOR`.

## After installing

```sh
heatshrink -V          # version
heatshrink -h          # usage
```

If you built from source, `ctest --test-dir build --output-on-failure` runs the three suites; see
[Testing](Testing) for what they cover.
