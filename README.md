# Panfrost for Mali Bifrost on kbase

A port of Mesa's Panfrost OpenGL driver to Arm Mali Bifrost GPUs on stock Android, based on Mesa
26.3.0-devel. It provides desktop OpenGL 4.6 core (4.5 on the Mali-G71 and G72, which cannot run
subgroup votes) and OpenGL ES 3.2 through EGL, and runs on the kernel driver the phone already has
(Arm's kbase, `/dev/mali0`), so it needs no root and no custom kernel.

Tested on the Mali-G76 (Galaxy S10e, Exynos 9820) and the Mali-G72 (Galaxy Tab S6 Lite, Exynos
9611).

## What works

- Desktop OpenGL 4.6 core (4.5 on the Mali-G71 and G72) and OpenGL ES 3.2, through the kbase
  job interface.
- Geometry shaders and tessellation, which Bifrost does not have in hardware, emulated with
  compute jobs.
- Compute shaders with up to 1024 invocations per workgroup: Bifrost runs 256, so each hardware
  invocation does the work of several.
- 64-bit floats in software, viewport arrays, cull distances, query buffer objects and indirect
  draw parameters.
- Presentation through Android's gralloc.
- Minecraft Java through MojoLauncher's Panfrost renderer.

Not done yet: a geometry shader together with tessellation, a tessellation evaluation shader
without a control shader, transform feedback from a geometry or tessellation shader, and
rendering to layers from a geometry shader.

## Requirements

Tools:

| Tool | Version | Notes |
|---|---|---|
| Linux or WSL | | the host tools need LLVM |
| Android NDK | r29 tested | the API 31 aarch64 compiler and `llvm-strip` |
| Meson | 1.4.0 or newer | |
| Ninja | any recent | |
| Python | 3.10 or newer | with `mako`, `packaging` and `pyyaml` |
| flex and bison | any recent | |
| pkg-config | any recent | |
| LLVM, clang, libclc, SPIR-V LLVM translator | one major version, 21 tested | for the host tools |

On Ubuntu:

```sh
sudo apt install meson ninja-build pkg-config flex bison python3-mako python3-packaging \
    python3-yaml llvm-21-dev libclang-21-dev clang-21 libclc-21-dev libllvmspirvlib-21-dev
```

Dependencies are fetched by Meson on the first configure, so that step needs network access:

| Library | Version | Use |
|---|---|---|
| libdrm | 2.4.133 | linked statically |
| zlib | 1.3.1 | linked statically |
| Expat | 2.5.0 | required by the configure step, not linked into the libraries |

No Android platform libraries are needed: the build uses Mesa's Android stubs.

## Building

```sh
./build.sh /path/to/android-ndk
```

The NDK path can also come from `ANDROID_NDK_HOME` or `ANDROID_NDK_ROOT`. The script first builds
three host tools into `build-host/` (`mesa_clc`, `vtn_bindgen2`, `panfrost_compile`: the driver's
OpenCL helper kernels are compiled with them, so they come from this tree). It then builds
`libEGL_mesa.so`, `libGLESv2_mesa.so` and `libgallium_dri.so` into `build-android/` (set
`BUILD_DIR` to change it), strips them, and writes a zip with them and `NOTICE.txt` to `dist/`.

`tools/glprobe/` has a small program that checks the libraries from `adb shell`.

## Runtime switches

| Property | Environment | Effect |
|---|---|---|
| | `MESA_KBASE_NODE` | the kbase device to open (default `/dev/mali0`); set it for a surfaceless EGL display, which otherwise only looks for DRM devices |
| `debug.mesa.pan.stall.log` | `PAN_STALL_LOG` | `true` logs every shader compile that takes over 5 ms |

## Disclaimer

This project was developed with heavy use of AI tools. Every change is built and tested on the
devices above before it is published.

## License

The changes are MIT licensed (`LICENSE`). Files from Mesa keep the license in their headers,
mostly MIT; `THIRD_PARTY_NOTICES.md` lists the files under other licenses and `LICENSES/` has the
full texts. The notices for everything compiled into the libraries ship in the package as
`NOTICE.txt`.

This project is not affiliated with or endorsed by Arm, Samsung or the Mesa project. Arm and Mali
are trademarks of Arm Limited. Samsung, Galaxy and Exynos are trademarks of Samsung Electronics.
