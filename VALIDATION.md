# Native-only source validation — 2026-12-11

Validation ran on the M6 Linux development host. This standalone native-only
variant has not replaced the core in TBA.

## Source boundary

- 112 core source/dependency/documentation files, preserving upstream legal
  notices and credits.
- Eleven modified upstream files carry dated change notices. Apart from those
  comments, only the native main-loop source differs from the frozen G2 core
  implementation retained for the application.
- Native scanline rendering and its following HBlank DMA work retain their
  original ordering. The optional observation integration is excluded.
- No observation interface source, header, call site, symbol or interface
  documentation is included. Source and built-library scans check this boundary.
- TBA frontend, bridge, expanded-view renderer, game profiles and prior private
  repository history are outside this source snapshot.
- `CORE_SOURCE_MANIFEST.json` and `CORE_SHA256SUMS` identify every core file.
  `.gitattributes` preserves source bytes across checkouts.

## Fresh builds

Both root-CMake Release builds completed all 29 compile/link steps:

| Target | Toolchain | Output bytes | SHA256 |
| --- | --- | ---: | --- |
| Linux x86_64 | Clang/Clang++ 21.1.8 | 825192 | `c1ff2948cd556ed8bc1b975d7b4539ee2fd86503e640ae70eb65a6c7f4b6d11c` |
| Android ARM64, API 26 | NDK 28.2.13676358, Clang 19.0.1, STL none | 2821088 | `beba450fa6a772c8951a801b64994381aaeb124cdcb52461fb8c0cf3be31e09f` |

Both libraries preserve the standard libretro export set. The excluded custom
observation export and its associated identifiers are absent. Output remains
`libgpsp.so` with that SONAME; runtime gpSP identity is preserved.
The repository supplies source, not these build artifacts.

## Native execution comparison

The original project Skywell homebrew and the upstream GPL open BIOS replacement
were used locally as fixtures. No proprietary game or original Nintendo BIOS was
used. An external host used the standard libretro interface only.

For each CPU route, dynamic recompiler and interpreter, the original frozen G2
ran without an observation client, alongside this native-only variant. Each
library ran 300 frames from the same raw checkpoint, then 300 more frames from
its own saved endpoint. Actual backend selection was checked in each loaded
library. The fixed comparison order was retained, with no replacement runs.

All 32 comparison checks passed across the two routes:

- Complete native 240×160 RGB565 frame streams and ordered stereo PCM match.
- Start/end cartridge backups and complete raw state bytes match.
- Restored checkpoint continuations and per-frame functional records match.
- Each run delivered the expected frame callbacks without duplicates, positive
  guest progress, nonblack final pixels and nonempty PCM.

This covers 2,400 comparison guest frames in total, plus 64 baseline fixture
preparation frames. It establishes bounded native equivalence for this fixture,
not whole-game compatibility or physical accuracy.

## Limits

No device was accessed, APK built or app installed. Android was cross-compiled,
not executed on a handheld. No thermal, performance, physical audio/control or
release-acceptance claim follows. Historical upstream encoder tests are retained
but were not rerun here.

The upstream open BIOS replacement and paired source/build files remain included;
rebuilding that BIOS with its historical toolchain is unverified. Inherited source
formatting is preserved. New publication files and inserted change notices are
checked separately for whitespace.

This native-only source variant is not the exact corresponding source of the
core currently bundled with TBA. Publishing it does not establish licensing
compliance for the complete TBA application.
