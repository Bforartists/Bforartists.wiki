# Dependencies & GPU Setup

> 🧰 **What to install before building, and which GPU backend to choose.**

Most of Bforartists (and Blender) can be built **without a GPU** — the compute toolkits below are only needed to compile GPU rendering support for Cycles. Several install guides deliberately install the **toolkit only, with no driver and no physical Nvidia GPU required**.

---

## Which GPU backend do I need?

| Backend | Vendor | Typical version | Platform guides |
|---------|--------|-----------------|-----------------|
| 🟩 **CUDA** | Nvidia | 11.4.1 / 12.8 | [11.4.1 Linux](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Linux) · [11.4.1 Windows](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Windows) · [12.8 Ubuntu 24.04](https://github.com/Bforartists/Bforartists/wiki/How-to-install-CUDA-12.8-on-Ubuntu-24.04) |
| 🟥 **HIP** | AMD | 5.3.2 / 6.4.3 | [5.3.2 Fedora 38](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-5.3.2-Fedora-Linux-38) · [6.4.3 Ubuntu 24.04](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-6.4.3-on-Ubuntu-24.04) · [Compiler](https://github.com/Bforartists/Bforartists/wiki/Install-HIP-5.3.2-Compiler-Linux) · [Windows](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-on-Windows) |
| 🟦 **OptiX** | Nvidia | 7.3 | [OptiX 7.3 (Linux)](https://github.com/Bforartists/Bforartists/wiki/Install-OptiX-7.3-on-Linux) |

> 💡 The CUDA **11.4.1** toolkit was the version used by official Blender release builds as of early 2023 — check Blender's current pipeline config for the latest target.

---

## CUDA

- 🟩 [CUDA 11.4.1 Toolkit only (Linux)](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Linux)
- 🟩 [CUDA 11.4.1 Toolkit only (Windows)](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Windows)
- 🟩 [CUDA 12.8 (Ubuntu 24.04)](https://github.com/Bforartists/Bforartists/wiki/How-to-install-CUDA-12.8-on-Ubuntu-24.04)

> ⚠️ On Ubuntu 22.04 and distributions with GLIBC 2.35, GCC 11 has known issues — see the note in the Linux CUDA page.

---

## HIP (AMD)

- 🟥 [HIP SDK 5.3.2 (Fedora Linux 38)](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-5.3.2-Fedora-Linux-38)
- 🟥 [HIP SDK 6.4.3 (Ubuntu 24.04)](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-6.4.3-on-Ubuntu-24.04)
- 🟥 [HIP 5.3.2 Compiler (Linux)](https://github.com/Bforartists/Bforartists/wiki/Install-HIP-5.3.2-Compiler-Linux)
- 🪟 [HIP SDK on Windows](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-on-Windows) — install to a path **without spaces** (e.g. `C:\ROCm`) and install `perl` via Scoop

---

## OptiX

- 🟦 [OptiX 7.3 (Linux)](https://github.com/Bforartists/Bforartists/wiki/Install-OptiX-7.3-on-Linux)

Supply the SDK to the build with:

```bash
BUILD_CMAKE_ARGS="-DOPTIX_ROOT_DIR=/usr/local/NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64" make release
```

You can also define `OPTIX_ROOT_DIR` as an environment variable.

---

## Related

- 🏗️ [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists) — build flow and `make` targets
- 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) — GPU / HIP pitfalls
