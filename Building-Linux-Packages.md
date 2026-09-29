<!-- Formerly "How to create an AppImage on Linux" — broadened into the Linux packaging guide. -->

# Building Linux Packages

> 🐧 **Build the Linux release packages: `.deb`, `.tar.xz` and `.AppImage`.**

All three come from the **same release build** — build once, then package it as many ways as you need. Run everything from a **Linux release build** (Ubuntu or Rocky/Fedora).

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

## 2. Build the `.deb`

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

## 3. Build the `.tar.xz`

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

> 📦 The `make release` target can also emit a `.tar.gz`/`.zip` directly via `cpack -G TGZ` / `cpack -G ZIP` in the release build folder.

---

## 4. Build the `.AppImage`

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

## 5. Upload

Attach the `.deb`, `.tar.xz` and `.AppImage` to the **GitHub release** for that version — see [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists).

---

## Related

- 📦 [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) — the overall release checklist
- 🍎 [Building Bforartists on macOS](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-macOS)
- 📦 [Updating the Flatpak](https://github.com/Bforartists/Bforartists/wiki/Updating-the-Flatpak)
- 🪟 [MSIX for the Windows Store](https://github.com/Bforartists/Bforartists/wiki/How-to-create-a-.msix-file-for-the-Windows-Store)
- 🏗️ [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists)
