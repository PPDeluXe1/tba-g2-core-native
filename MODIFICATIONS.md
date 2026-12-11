# Modifications

Base: libretro/gpsp revision
[`5819380c2ffb0900219d700a382ee68c464ebb99`](https://github.com/libretro/gpsp/tree/5819380c2ffb0900219d700a382ee68c464ebb99).
The upstream legal notices and credits remain preserved.

## 2026-11-23 — G1 C++ compatibility

Active C implementation files are compiled as C++17. The source adaptations add
explicit C linkage, rename a C++ reserved identifier, supply IO-write declarations,
and make required pointer and character conversions explicit. These are minimal
compatibility edits, not an object-oriented redesign. Native assembly is retained.

## 2026-12-04 — G2 statistics removal

Remove the unused `oam_update_count`, `gbc_update_count` and `flush_ram_count`
statistics, their declarations, definitions, increments and resets, and obsolete
commented reports. Essential emulation state and timing remain separate from this
removed bookkeeping.

## 2026-12-11 — Native-only publication

Prepare this standalone native-only variant, its root CMake build recipe,
documentation, source manifest and checksums. Prominent modification notices were
added to the eleven changed upstream files. This is a distinct source variant,
not the exact corresponding source of the core currently bundled with TBA.

| File under `core/` | Adaptation present in this variant |
| --- | --- |
| `common.h` | Explicit C linkage for shared declarations. |
| `cpu_threaded.c` | Explicit C linkage; remove unused RAM-flush statistics. |
| `gba_memory.c` | Rename a C++ reserved identifier; explicit character conversions. |
| `gba_memory.h` | IO-write declarations for C++ linkage consistency. |
| `libretro/libretro-common/file/file_path.c` | Explicit pointer const conversion. |
| `libretro/libretro-common/vfs/vfs_implementation.c` | Explicit C linkage for an external declaration. |
| `libretro/libretro.c` | Explicit allocated-memory pointer conversion. |
| `main.c` | Explicit character conversions; remove unused statistics and reports; native-only publication. |
| `main.h` | Remove unused statistic declarations. |
| `memmap.h` | Explicit C linkage for memory-map declarations. |
| `sound.c` | Explicit character conversions; remove unused audio-update statistics. |

No frontend, expanded-view renderer or application integration is supplied here.
Publication does not establish GPL compliance for the full TBA application.
See [validation](VALIDATION.md) for checked properties and remaining limitations.
