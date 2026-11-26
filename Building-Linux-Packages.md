<!-- Formerly "How to create an AppImage on Linux" — broadened into the Linux packaging guide. -->

# Building Linux Packages

> 🐧 **Build the Linux release packages: `.deb`, `.tar.xz` and `.AppImage`.**

All three come from the **same release build** — build once, then package it as many ways as you need. Run everything from a **Linux release build** (Ubuntu or Rocky/Fedora).

> 🪟 **Building from Windows?** [Building Linux Releases in WSL](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Releases-in-WSL) does the build and all three packages with one command, in Rocky Linux 8.

> 💡 Start from a release build that has the GPU backends enabled — see [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup).

---

## 1. Build the release

The release package must be built with the GPU toolchains enabled.

1. **Fetch and pull** the repository (do **not** run `make update` at this stage if your libraries are already in place):

   ```bash
   git fetch
   git pull
   ```

2. **Configure with CMake.** Enable:

   | Option | Value |
   |--------|-------|
   | `WITH_CYCLES_CUDA_BINARIES` | ON |
   | `WITH_CYCLES_DEVICE_OPTIX` | ON |
   | `WITH_CYCLES_HIP_BINARIES` | ON |
   | `WITH_CYCLES_DEVICE_HIPRT` | ON |
   | `WITH_CYCLES_DEVICE_ONEAPI` / `WITH_CYCLES_ONEAPI_BINARIES` | ON |
   | `OPTIX_ROOT_DIR` | `/usr/local/NVIDIA-OptiX-SDK-8.0.0-linux64-x86_64` |
   | `WITH_STATIC_LIBS` | ON |
   | `WITH_INSTALL_PORTABLE` | OFF |

   Configure and **Generate**.

3. **Build and install** from the build folder:

   ```bash
   make
   make install -j4
   ```

4. **Test.** Open the `bin` folder in a terminal and run:

   ```bash
   ./bforartists
   ```

   Confirm CUDA, OptiX and HIP were compiled in (check the Cycles device settings).

> 💡 You can also drive the whole thing with `make release` — see [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists).

---

## 2. Package with the repo script

The repository ships `tools/utils/bforartists_package_linux.sh`, which builds all three packages from a finished `make release` build in one pass. It stages a clean `bin` first — pruning stale versioned datafiles dirs (e.g. a `5.3` dir left over after a Blender base bump) and stripping build-time binaries (`makesdna`, `makesrna`, `datatoc`, `msgfmt`, `shader_tool`, `zstd_compress`).

```bash
# .AppImage + .deb + .tar.xz into ../build_output/
./tools/utils/bforartists_package_linux.sh all

# or a single format
./tools/utils/bforartists_package_linux.sh deb

# devbuild for devbuilds.bforartists.com
./tools/utils/bforartists_package_linux.sh tar devbuild
```

Run with `--help` for all options. Paths can be overridden via `BFA_BUILD_DIR`, `OUTPUT_DIR` and `APPIMAGETOOL`. Requirements: `appimagetool` for the AppImage, `dpkg` for the deb, `xz` for the tar.

Produced filenames:

| Package | Release | Devbuild (`devbuild` arg) |
|---------|---------|---------------------------|
| tar | `Bforartists-<version>-Linux.tar.xz` | `linux-devbuild-DD-MM-YYYY.tar.xz` |
| deb | `bforartists_<version>.deb` | — |
| AppImage | `Bforartists-<version>-x86_64.AppImage` | — |

The sections below document the manual equivalents, kept for reference.

---

## 3. Build the `.deb`

1. Go into the Debian control folder and bump the version in the `control` file:

   ```
   <deb-package>/bforartists/DEBIAN/control
   ```

2. Copy the **contents of the build's `bin` folder** into:

   ```
   <deb-package>/bforartists/opt/bforartists
   ```

3. From the folder **containing** `bforartists/`, remove the old `.deb` and build:

   ```bash
   dpkg -b bforartists bforartists.deb
   ```

4. When it finishes, install it by double-clicking and **test it**.

5. Rename to the release format:

   ```
   bforartists5_###.deb
   ```

---

## 4. Build the `.tar.xz`

1. Copy the compiled `bin` contents into a pack folder, e.g.:

   ```
   Bforartists-#.#.#-Linux
   ```

2. Right-click → **Compress** to `.tar.xz` (or use the terminal):

   ```bash
   tar -cJf Bforartists-#.#.#-Linux.tar.xz Bforartists-#.#.#-Linux
   ```

3. Rename to the release format:

   ```
   Bforartists-#.#.#-Linux.tar.xz
   ```

> 📦 `make package_archive` in the build folder produces the same thing — a flat `.tar.xz` from `bin/` into the build's `release/` dir. (`cpack -G TGZ` is not usable: it embeds the absolute build path in the archive.)

---

## 5. Build the `.AppImage`

The AppImage is produced from the `.tar.gz` of the release using [`pkg2appimage`](https://github.com/AppImageCommunity/pkg2appimage).

1. Install the prerequisites:

   ```bash
   # Rocky 8/9 or Fedora
   sudo dnf install -y wget fuse

   # Ubuntu 22+
   sudo apt install -y wget libfuse2
   ```

2. Take a `.tar.gz` of the Bforartists release, and **`cd` into the folder containing it**:

   ```bash
   cp Bforartists-*-Linux.tar.gz Bforartists-Linux.tar.gz
   wget https://iyadahmed.github.io/files/Bforartists.yml
   wget --output-document=pkg2appimage.AppImage https://github.com/AppImageCommunity/pkg2appimage/releases/download/continuous/pkg2appimage-1807-x86_64.AppImage
   chmod +x ./pkg2appimage.AppImage
   ./pkg2appimage.AppImage Bforartists.yml
   ```

3. If all went well the AppImage is inside a folder named **`out`** — rename it to indicate the release number:

   ```
   Bforartists-#.#.#-x86_64.AppImage
   ```

---

## 6. Upload

Attach the `.deb`, `.tar.xz` and `.AppImage` to the **GitHub release** for that version — see [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists).

---

## Related

- 📦 [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) — the overall release checklist
- 🍎 [Building Bforartists on macOS](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-macOS)
- 📦 [Updating the Flatpak](https://github.com/Bforartists/Bforartists/wiki/Updating-the-Flatpak)
- 🪟 [MSIX for the Windows Store](https://github.com/Bforartists/Bforartists/wiki/How-to-create-a-.msix-file-for-the-Windows-Store)
- 🏗️ [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists)
