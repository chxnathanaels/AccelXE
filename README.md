# AccelXE

A Metal driver for Intel Iris Xe (Xe-LP, gfx 12.0) on macOS. It compiles Apple's shaders straight to
Intel GPU code: Metal → AIR → NIR → Intel machine code, with no Vulkan or SPIR-V in between.

Target: Raptor Lake-U `8086:A7A1` (ThinkPad T14 Gen 4, Core i5-1345U) on macOS Tahoe. The command
writers cover the whole Xe-LP family, but no other chip has been tried.

AccelXE is a port of [NativeXe](https://github.com/kc0ver/NativeXe), which was written for the Arc 130T
(gfx 12.7). It runs on the kernel driver of
[XeGfx](https://github.com/rodgod-rr/XeGfx-intel-drivers) and does not replace it.

## Status

**Early.** It is loaded into one test program, not into the system.

First run on the T14 (30 December 2026): compute shaders and a first triangle came out right, about as fast
as XeGfx. Two things failed and are fixed since, not yet run again there: a vertex layout change sent for one
stage only, which hung the GPU, and atomics, which went to the wrong buffer.

| Checked on a build machine | How |
|---|---|
| GPU commands | thousands of random draws, dispatches and copies decoded with Mesa's own decoder, no unknown or misplaced packet |
| Same state as XeGfx's path | packets compared field by field with Mesa's Vulkan driver (ANV) for the same chip and the same work |
| Original chip untouched | the gfx 12.5 build still emits NativeXe's bytes exactly |
| The whole driver | the test program runs through it on macOS 26 with a stand-in for the GPU; every address is checked against its buffer |

Apple's own shaders from macOS 26.7.3, compiled for this chip on the build machine:

| Library | Compiles | Main reason for the rest |
|---|---|---|
| SkyLight (window server) | 30 of 31 | one texture operation |
| QuartzCore (Core Animation) | 150 of 180 | tile (imageblock) shaders, more than two color targets |
| RenderBox (SwiftUI drawing) | 53 of 82 | stages other than vertex, fragment and compute; linked functions |
| VectorKit (Maps) | 309 of 343 | vertex textures |
| SceneKit | 239 of 339 | texture operations in compute shaders |

Core Image is mostly stitched at run time, so its static library says little (76 of 3,965 stand alone).

| Not known yet | |
|---|---|
| Textured drawing, atomics, depth, two targets | needs the next run on the laptop |
| Speed under real load | needs the laptop |
| Sleep and wake | needs the laptop |

## What the port changes

- compute through `MEDIA_VFE_STATE`, `MEDIA_CURBE_LOAD`, `MEDIA_INTERFACE_DESCRIPTOR_LOAD` and `GPGPU_WALKER`;
  Xe-LP has no `COMPUTE_WALKER`
- arguments and thread numbers as push constants instead of inline data
- Y tiling instead of Tile4, in surfaces and in CPU copies
- binding tables in the first 64 KiB of the surface state window
- spill memory for vertex, fragment and compute shaders
- the hardware workarounds Mesa lists for Raptor Lake, and its one-time context setup
- the real number of GPU units from the kernel, which sets thread, L3 and URB limits and the pixel balance
- cached instead of write-combined CPU mappings, because CPU and GPU share the last level cache

And for speed or completeness:

- a state packet that did not change is not sent again (51 textured draws: 1,224 dwords)
- small constants are loaded into registers before the shader starts
- a guard band for clipping, no per-draw drawing rectangle
- culling, winding, depth bias, depth clamp, wireframe, exact viewports, every vertex format the
  hardware can fetch

## Missing

MSAA, vertex textures, cube and array render targets, more than two color targets, indirect draws,
occlusion queries, tessellation, mesh shaders, ray tracing, render compression, hierarchical depth.
Apps that need one of these must stay on XeGfx.

## Build

macOS 26 with Xcode 26 and its Metal toolchain, Python 3.10 or newer with meson, ninja, mako, packaging
and pyyaml, and bison from Homebrew.

```sh
bash native/metal/build-mesa-macos.sh             # Mesa 26.2.5, static libraries only
NX_GEN=120 bash native/metal/build.sh             # NX_GEN=125 builds the Arc 130T driver
```

## Test on a laptop

The workflow makes `AccelXE-uji.zip`. Unpack it and run `bash uji-accelxe.sh`: one test program loads the
driver, compares every result with the CPU or with the driver in use, and times both. Nothing is installed.

`NX_BACKEND=null` builds the driver against `tests/xelp/nx_backend_null.cpp`, which records what would
have reached the GPU. `tests/xelp` also has the command stress test, the decoder check, the comparison
with ANV, the shader coverage tool and the on-device test.

## License

BSD-2-Clause, see [LICENSE](LICENSE). The AIR front end is BSD-2-Clause-Patent, Mesa is MIT and is not
included. See [NOTICE](NOTICE) and [licenses](licenses).
