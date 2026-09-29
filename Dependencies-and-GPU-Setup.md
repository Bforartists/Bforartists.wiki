# Dependencies & GPU Setup

> 🧰 **What to install before building, and which GPU backend to choose.**

Most of Bforartists (and Blender) can be built **without a GPU** — the compute toolkits below are only needed to compile GPU rendering support for Cycles. Several install guides deliberately install the **toolkit only, with no driver and no physical Nvidia GPU required**.

---

## Which GPU backend do I need?

| Backend | Vendor | Version | Guide |
|---------|--------|---------|-------|
| 🟩 **CUDA** | Nvidia | **13.4.1** (buildbot default; 12.9.1 also built; min tested 12) | [Installing the CUDA Toolkit](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-Toolkit) |
| 🟥 **HIP** | AMD | **7.2** Linux / **7.1** Windows (min 6.0) | [Installing the HIP SDK (ROCm)](https://github.com/Bforartists/Bforartists/wiki/Installing-HIP-SDK) |
| 🟦 **OptiX** | Nvidia | **8.0.0** (min 8.0.0) | [Installing the OptiX SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-OptiX-SDK) |
| 🔵 **oneAPI (Intel)** | Intel | **OCLOC 101.8424** (buildbot) | [Installing the Intel oneAPI OCLOC](https://github.com/Bforartists/Bforartists/wiki/Installing-OCLOC-oneAPI) |

> 💡 Versions are pinned in `build_files/buildbot/config/blender_version.cmake` (what official builds use) and `build_files/build_environment/cmake/versions.cmake` (`RELEASE_*` reference pins).

> 📖 **Cross-referenced with the [Blender Developer Handbook — Cycles GPU binaries](https://developer.blender.org/docs/handbook/building_blender/cycles_gpu_binaries/).** OptiX 8.0 and the HIP/oneAPI CMake flags match; CUDA and HIP versions here are **newer** than the public handbook because the Bforartists source tree pins them explicitly.

---

## CUDA

- 🟩 [Installing the CUDA Toolkit](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-Toolkit) — toolkit only, no driver or Nvidia GPU needed; runfile, apt and Windows installer variants

> ⚠️ The old CUDA 11.4.1 GLIBC / GCC-11 issue on Ubuntu 22.04 no longer applies — CUDA 12/13 are the tested targets.

---

## HIP (AMD)

- 🟥 [Installing the HIP SDK (ROCm)](https://github.com/Bforartists/Bforartists/wiki/Installing-HIP-SDK) — Ubuntu, Fedora/RHEL/Rocky and Windows; install to a path **without spaces** (e.g. `C:\ROCm`) and install `perl` via Scoop on Windows

> ℹ️ **HIP-RT** (hardware ray tracing) is a *separate* AMD GPUOpen SDK — it is **not bundled with ROCm**. The build environment fetches and builds it automatically for `make deps`; precompiled-lib builds can point `HIPRT_ROOT_DIR` at it.

---

## OptiX

- 🟦 [Installing the OptiX SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-OptiX-SDK)

Supply the SDK to the build with:

```bash
BUILD_CMAKE_ARGS="-DOPTIX_ROOT_DIR=/usr/local/NVIDIA-OptiX-SDK-8.0.0-linux64-x86_64" make release
```

You can also define `OPTIX_ROOT_DIR` as an environment variable.

---

## Intel oneAPI (OCLOC)

- 🔵 [Installing the Intel oneAPI OCLOC](https://github.com/Bforartists/Bforartists/wiki/Installing-OCLOC-oneAPI) — the offline compiler Cycles uses to AOT-build Intel GPU (SPIR-V) binaries. Point `OCLOC_INSTALL_DIR` at its `bin` folder and enable `WITH_CYCLES_DEVICE_ONEAPI` + `WITH_CYCLES_ONEAPI_BINARIES`.

---

## Related

- 🏗️ [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists) — build flow and `make` targets
- 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) — GPU / HIP pitfalls
