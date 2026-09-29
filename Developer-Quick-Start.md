# Developer Quick Start

> 🧭 **Get from zero to a running Bforartists build as fast as possible.**

Bforartists is a fork of Blender, so building it is very similar to building Blender. The main difference is that maintainers usually keep a **joint Bforartists + Blender environment** so both can be compared and merged.

> 💡 Looking to *contribute a merge*? Go straight to [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists) after your first successful compile.

---

## 1. Prerequisites

Install all of the following before you start:

| Tool | Why | Notes |
|------|-----|-------|
| **Git** | Clone sources, LFS | Add Git to your `PATH` so `make update` works |
| **Subversion (SVN)** | Pre-compiled libraries | e.g. TortoiseSVN with **Command Line Client Tools** on Windows |
| **CMake** | Build configuration | Add CMake to system `PATH` |
| **Compiler toolchain** | Build | Visual Studio 2019/2022 with *Desktop Development with C++* (Windows); `gcc-toolset-11` (Rocky/RHEL) |
| **Python 3 + `zstandard`** | Theme tooling | `python -m pip install zstandard` |

> 🪟 On Windows you must use **`cmd.exe`**, not PowerShell, for the build commands in the Windows guide.

---

## 2. Pick your platform

| Platform | Follow this guide |
|----------|-------------------|
| 🪟 **Windows 10 / 11** | [Building Bforartists on Windows](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-Windows) |
| 🐧 **Rocky 8 / RHEL** | [Building on Rocky8 Linux](https://github.com/Bforartists/Bforartists/wiki/Building-a-Bforartists-(or-Blender)-3.5-release-build-on-Rocky8-Linux) |

Optional GPU acceleration for Cycles rendering:

| Backend | Guide |
|---------|-------|
| 🟩 **CUDA** | [CUDA 11.4.1 (Linux)](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Linux) · [Windows](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Windows) · [12.8 Ubuntu 24.04](https://github.com/Bforartists/Bforartists/wiki/How-to-install-CUDA-12.8-on-Ubuntu-24.04) |
| 🟥 **HIP** | [5.3.2 Fedora 38](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-5.3.2-Fedora-Linux-38) · [6.4.3 Ubuntu 24.04](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-6.4.3-on-Ubuntu-24.04) · [Compiler (Linux)](https://github.com/Bforartists/Bforartists/wiki/Install-HIP-5.3.2-Compiler-Linux) · [Windows](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-on-Windows) |
| 🟦 **OptiX** | [OptiX 7.3 (Linux)](https://github.com/Bforartists/Bforartists/wiki/Install-OptiX-7.3-on-Linux) |

See [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup) for which version to choose.

---

## 3. Get the sources

```bash
git clone https://github.com/Bforartists/Bforartists.git
cd Bforartists
make update      # downloads libraries, submodules and LFS files
```

> ⚠️ `make update` pulls several gigabytes of pre-compiled libraries and LFS files. It can take a while and occasionally fails on LFS — see [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) if it does.

---

## 4. First build

```bash
make lite        # fastest: most dependencies disabled, mostly the GUI
make debug       # feature-complete and quick enough for testing
make release     # slow, GPU-heavy — full release build
```

If the build succeeds, the application launches from the `bin/` folder. 🎉

See [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists) for the full list of `make` targets and the build flow.

---

## 5. Next steps

- 🔧 Hit a wall? → [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting)
- 🔀 Ready to maintain the fork? → [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists)
- 📦 Cutting a release? → [AppImage](https://github.com/Bforartists/Bforartists/wiki/How-to-create-an-AppImage-on-Linux) · [MSIX](https://github.com/Bforartists/Bforartists/wiki/How-to-create-a-.msix-file-for-the-Windows-Store) · [Release documentation](https://github.com/Bforartists/Bforartists/wiki/How-to-prepare-documentation-for-a-release)
- 🤝 Want to help? → [Become a Developer](https://github.com/Bforartists/Bforartists/wiki/Become-a-Developer) · [Contributing](https://github.com/Bforartists/Bforartists/wiki/Contributing) · [Git Workflow & Know-How](https://github.com/Bforartists/Bforartists/wiki/Git-Workflow)
