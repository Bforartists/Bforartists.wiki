# Building Bforartists

> 🏗️ **Build hub — platforms, `make` targets and the build flow.**

Bforartists uses the same build system as Blender. Everything is driven by `make` targets from the repository root.

---

## Supported platforms

| Platform | Guide | Toolchain |
|----------|-------|-----------|
| 🪟 **Windows 10 / 11** | [Building Bforartists on Windows](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-Windows) | Visual Studio 2019/2022 + `cmd.exe` |
| 🐧 **Rocky 8 / RHEL** | [Building on Rocky8 Linux](https://github.com/Bforartists/Bforartists/wiki/Building-a-Bforartists-(or-Blender)-3.5-release-build-on-Rocky8-Linux) | `gcc-toolset-11` |

MAC and other distributions are built by contributors — see the [Credits Page](https://github.com/Bforartists/Bforartists/wiki/Bforartists-Credits-page).

---

## Build flow

```mermaid
graph LR
    A[Clone sources] --> B[make update<br/>libraries / submodules / LFS]
    B --> C[CMake configure<br/>via make target]
    C --> D{Which target?}
    D -->|fast| E[make lite]
    D -->|testing| F[make debug]
    D -->|release| G[make release]
    E --> H[Launch from bin/]
    F --> H
    G --> H
```

---

## `make` targets

| Command | Speed | Use it for |
|---------|-------|------------|
| `make update` | — | Download/refresh libraries, submodules and LFS files |
| `make lite` | ⚡ Very fast | Getting the GUI up quickly; most dependencies disabled |
| `make debug` | 🚀 Fast | Day-to-day development — feature-complete and quick |
| `make release` | 🐢 Slow (GPU-heavy) | Testing GPU backends (CUDA / HIP / OptiX); long builds |
| `make full` | 🐢 Slow | Building most of the way toward a full release |
| `make ninja debug` | 🚀 Fast | Multi-threaded build (requires [Ninja](https://ninja-build.org/) installed and on `PATH`) |

> 💡 For a release build with OptiX, supply the SDK path, for example:
> ```bash
> BUILD_CMAKE_ARGS="-DOPTIX_ROOT_DIR=/usr/local/NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64" make release
> ```

---

## Where the build goes

- Executables and runtime files land in the **`bin/`** folder.
- A release build also produces a package source folder (e.g. `build_linux_release`) that can be turned into `.tar.gz`, `.zip` or [AppImage](https://github.com/Bforartists/Bforartists/wiki/How-to-create-an-AppImage-on-Linux).

---

## GPU acceleration

Cycles GPU rendering requires a toolkit at build time:

- 🟩 **CUDA** — [11.4.1 Linux](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Linux) · [11.4.1 Windows](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Windows) · [12.8 Ubuntu 24.04](https://github.com/Bforartists/Bforartists/wiki/How-to-install-CUDA-12.8-on-Ubuntu-24.04)
- 🟥 **HIP (AMD)** — [5.3.2 Fedora 38](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-5.3.2-Fedora-Linux-38) · [6.4.3 Ubuntu 24.04](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-6.4.3-on-Ubuntu-24.04) · [Compiler](https://github.com/Bforartists/Bforartists/wiki/Install-HIP-5.3.2-Compiler-Linux) · [Windows](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-on-Windows)
- 🟦 **OptiX** — [7.3 Linux](https://github.com/Bforartists/Bforartists/wiki/Install-OptiX-7.3-on-Linux)

See [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup) to choose.

---

## Related

- 🎨 [Changing the Default Theme](https://github.com/Bforartists/Bforartists/wiki/How-to-Change-the-Default-Theme) — recompiling theme presets
- 📜 [Batch Script Rendering (Windows)](https://github.com/Bforartists/Bforartists/wiki/Batch-Script-Rendering-Windows) — headless rendering from a `.bat` file
- 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) — when the build fails
