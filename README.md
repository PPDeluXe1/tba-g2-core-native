# TBA G2 Core — Native Variant

A standalone native 240×160 variant of the gpSP-derived G2 core, based on
[libretro/gpsp](https://github.com/libretro/gpsp) revision
[`5819380c2ffb0900219d700a382ee68c464ebb99`](https://github.com/libretro/gpsp/tree/5819380c2ffb0900219d700a382ee68c464ebb99).
It retains the G1 C++ compatibility adaptation and G2's removal of three unused
statistics counters. It is separate from the independently developed historical
D Core.

This repository excludes TBA's frontend, integration bridge, expanded-view
renderer and observation extensions. **This native-only variant is not the exact
corresponding source of the core currently bundled with TBA.** Publishing this
repository does not establish GPL compliance for the complete TBA application.

## Source and licence

Original copyrights and licence notices remain intact. See [COPYING](COPYING),
[credits](CREDITS.md), the [upstream README](core/README.md),
[original gpSP documentation and credits](core/original_readme.txt), and individual
source files. Most core files specify GPL version 2 or later; included permissive
and BSD-style components retain their own notices.
New publication build/documentation material is provided under GPL-2.0-or-later.

This release supplies source and build instructions, not a prebuilt core or app.
It also retains the upstream open replacement BIOS binary with its source and
build files. The [replacement BIOS README](core/bios/README.md) declares GPL2 and
credits Normmatt and the VBA/VBA-M team. Rebuilding that BIOS is unverified. No
proprietary game ROM, proprietary Nintendo BIOS, owner save or save state is
supplied.

See [modifications](MODIFICATIONS.md), [validation](VALIDATION.md),
[source manifest](CORE_SOURCE_MANIFEST.json), and [source checksums](CORE_SHA256SUMS).
The upstream feature list is historical documentation, not fresh validation of
every feature or platform in this variant.

## Build

The root CMake recipe builds Linux x86_64 or Android ARM64. It compiles the active
C implementation files as C++17 and retains the native assembly backend. Use a
Clang toolchain, CMake 3.22 or later, and a supported build tool.

Linux x86_64:

```sh
cmake -S . -B build/linux -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
cmake --build build/linux
```

Android ARM64, using Android NDK 28.2.13676358 and API 26:

```sh
export ANDROID_NDK_HOME=/path/to/android-ndk
cmake -S . -B build/android-arm64 -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_TOOLCHAIN_FILE="$ANDROID_NDK_HOME/build/cmake/android.toolchain.cmake" \
  -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-26 -DANDROID_STL=none
cmake --build build/android-arm64
```

The defaults select `G2` and this repository's `core/` directory. Output is
`libgpsp.so` in the selected build directory; its SONAME remains `libgpsp.so`.
This is a core library requiring a compatible frontend, not a standalone game
player or an APK. Refer to [validation](VALIDATION.md) for what was actually checked.

Use the root CMake recipe for this configuration. The preserved upstream Makefile
and Android.mk files describe historical upstream builds, rather than the C++
configuration validated here.

To verify the published core source from the repository root:

```sh
sha256sum -c CORE_SHA256SUMS
```
