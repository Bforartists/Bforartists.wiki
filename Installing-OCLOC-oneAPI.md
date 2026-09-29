# Installing the Intel oneAPI OCLOC

> 🔵 Install Intel's **OCLOC** offline compiler so Cycles can build Intel GPU (oneAPI) binaries.

OCLOC is Intel's OpenCL offline compiler — a small, standalone component of oneAPI. Cycles uses it to Ahead-Of-Time (AOT) compile its Intel GPU SPIR-V kernels. It's a quick install, and the build normally finds it on its own.

---

## Quick start

1. Download and install the **ocloc** component from Intel's oneAPI standalone components page:
   https://www.intel.com/content/www/us/en/developer/articles/tool/oneapi-standalone-components.html#inpage-nav-5-3
   (Entry `5-3`, "Intel® OCLOC". You don't need the full oneAPI toolkit.)
2. Enable oneAPI for Cycles — both flags are **already ON** in `build_files/cmake/config/blender_release.cmake`:

   ```
   WITH_CYCLES_DEVICE_ONEAPI   = ON
   WITH_CYCLES_ONEAPI_BINARIES = ON
   ```
3. Configure and build. That's it — the installer's path is detected automatically.

---

## If it isn't detected

Only if the build can't find it, point `OCLOC_INSTALL_DIR` at the **`bin`** folder of the install:

```
OCLOC_INSTALL_DIR = C:\Program Files (x86)\Intel\oneAPI\ocloc\<version>\bin
```

---

## Version

- Official pin: **101.8424** (`build_files/buildbot/config/blender_version.cmake`)
- The old `build_files/config/pipeline_config.yaml` referenced `101.6557`; a nearby build number such as `101.6559` works fine if you can't find the exact one.
- The build environment can also build `25.31.34666.3` from Intel's compute-runtime source.

---

## What it builds

- **Architectures:** `dg2 mtl arl-h bmg lnl ptl`
- **Targets:** `spir64 spir64_gen`
- **Parallel jobs:** `SYCL_OFFLINE_COMPILER_PARALLEL_JOBS` (defaults to 6) — more jobs compile faster but use more RAM.

---

## References

- 🧭 Blender handbook — Cycles GPU binaries, Intel: https://developer.blender.org/docs/handbook/building_blender/cycles_gpu_binaries/#intel
- 🔵 Intel oneAPI standalone components: https://www.intel.com/content/www/us/en/developer/articles/tool/oneapi-standalone-components.html

---

## Related

- ⚙️ [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup)
- 🟩 [Installing the CUDA Toolkit](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-Toolkit)
- 🟥 [Installing the HIP SDK (ROCm)](https://github.com/Bforartists/Bforartists/wiki/Installing-HIP-SDK)
- 🟦 [Installing the OptiX SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-OptiX-SDK)
- 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting)
