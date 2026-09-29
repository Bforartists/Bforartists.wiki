# Building Bforartists

> 🏗️ **Build hub — platforms, `make` targets and the build flow.**

Bforartists uses the same build system as Blender. Everything is driven by `make` targets from the repository root.

> 📖 **Cross-referenced with the official [Blender Developer Handbook — Building Blender](https://developer.blender.org/docs/handbook/building_blender/).** Where the two differ, this wiki follows the Bforartists source tree.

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
| `make help` | — | List all available commands |
| `make update` | — | Download/refresh libraries, submodules and LFS files |
| `make test` | — | Run the automated tests |
| `make lite` | ⚡ Very fast | Getting the GUI up quickly; most dependencies disabled |
| `make debug` | 🚀 Fast | Day-to-day development — feature-complete and quick |
| `make release` | 🐢 Slow (GPU-heavy) | Testing GPU backends (CUDA / HIP / OptiX); long builds |
| `make full` | 🐢 Slow | Building most of the way toward a full release |
| `make ninja debug` | 🚀 Fast | Multi-threaded build (requires [Ninja](https://ninja-build.org/) installed and on `PATH`) |

> 💡 For a release build with OptiX, supply the SDK path, for example:
> ```bash
> BUILD_CMAKE_ARGS="-DOPTIX_ROOT_DIR=/usr/local/NVIDIA-OptiX-SDK-8.0.0-linux64-x86_64" make release
> ```

---

## Where the build goes

- By default `make` writes the build and project files to **`../build_<platform>`**, and the executable lands in **`../build_<platform>/bin`**.
- A release build also produces a package source folder (e.g. `build_linux_release`) that can be turned into `.tar.gz`, `.zip` or [`.deb` / `.tar.xz` / `.AppImage`](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Packages).

---

## Compiler versions

Official builds are compiled with these toolchains. This matches the [Blender Developer Handbook](https://developer.blender.org/docs/handbook/building_blender/) compiler table.

| Compiler | Recommended | Minimum |
|----------|-------------|---------|
| 🐧 Linux GCC | 14.2.1 | 14.0.0 |
| 🐧 Linux Clang | — | 17.0 |
| 🍎 macOS Xcode | 26.1.1 | 16.3 |
| 🪟 Windows Clang | 20.1.0 | 20.1.0 |
| 🪟 Windows Visual Studio x64 | 2022 (17.14.21) | 2022 (17.14.14) |
| 🪟 Windows Visual Studio arm64 | 2022 (17.14.23) | 2022 (17.14.23) |

> 💡 CUDA is sensitive to very new GCC versions — if the CUDA build fails, pass an older compiler, e.g. `make CC=gcc-12 CPP=g++-12 CXX=g++-12 LD=g++-12`. See [Installing the CUDA Toolkit](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-Toolkit#incompatible-compilers).

---

## GPU acceleration

Cycles GPU rendering requires a toolkit at build time:

- 🟩 **CUDA** — [Installing the CUDA Toolkit](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-Toolkit)
- 🟥 **HIP (AMD)** — [Installing the HIP SDK (ROCm)](https://github.com/Bforartists/Bforartists/wiki/Installing-HIP-SDK)
- 🟦 **OptiX** — [Installing the OptiX SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-OptiX-SDK)
- 🔵 **oneAPI (Intel)** — [Installing the Intel oneAPI OCLOC](https://github.com/Bforartists/Bforartists/wiki/Installing-OCLOC-oneAPI)

See [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup) to choose.

---

## Related

- 🚀 [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) — the full release checklist
- 🐧 [Building Linux Packages](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Packages) — `.deb`, `.tar.xz`, `.AppImage`
- 🍎 [Building Bforartists on macOS](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-macOS)
- 🎨 [Changing the Default Theme](https://github.com/Bforartists/Bforartists/wiki/How-to-Change-the-Default-Theme) — recompiling theme presets
- 📜 [Batch Script Rendering (Windows)](https://github.com/Bforartists/Bforartists/wiki/Batch-Script-Rendering-Windows) — headless rendering from a `.bat` file
- 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) — when the build fails
