# Building Bforartists on macOS

> 🍎 **Build Bforartists on macOS — with specific notes for Intel (x86_64) Macs.**

Bforartists uses the same build system as Blender, so the standard Blender macOS build applies. This page covers the **Intel** build in particular; Apple Silicon (arm64) builds are similar but need a different architecture flag.

> ⚠️ **This guide needs verification on current source.** The macOS build has historically been maintained by community contributors — if something here is stale, please correct it. See the [Credits Page](https://github.com/Bforartists/Bforartists/wiki/Bforartists-Credits-page).

---

## 1. Prerequisites

| Tool | Notes |
|------|-------|
| 🛠️ **Xcode** | Full Xcode (not just Command Line Tools), with the command line tools set: `xcode-select --install` |
| 🍺 **Homebrew** | Used to pull assorted build utilities |
| **CMake** | 3.21 or newer (Homebrew: `brew install cmake`) |
| **Git** + **Git LFS** | `brew install git git-lfs` |
| **Python 3** | For the auxiliary scripts |
| **Subversion** | For the precompiled libraries (`brew install svn`) |

---

## 2. Get the sources

```bash
git clone https://github.com/Bforartists/Bforartists.git
cd Bforartists
make update        # downloads libraries, submodules and LFS files
```

> ⚠️ `make update` pulls several gigabytes of libraries and LFS objects. If it stalls on LFS, see [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting).

---

## 3. Configure and build

### Intel (x86_64)

```bash
# Configure with CMake (or use the make wrapper)
cmake -S . -B ../build_macos -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES=x86_64
cmake --build ../build_macos -j$(sysctl -n hw.ncpu)
```

### Apple Silicon (arm64)

```bash
cmake -S . -B ../build_macos -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES=arm64
cmake --build ../build_macos -j$(sysctl -n hw.ncpu)
```

### Universal binary (both)

```bash
cmake -S . -B ../build_macos -DCMAKE_BUILD_TYPE=Release "-DCMAKE_OSX_ARCHITECTURES=x86_64;arm64"
cmake --build ../build_macos -j$(sysctl -n hw.ncpu)
```

> 💡 The `make` wrapper also works: `make release`. It picks sensible defaults, but you may still need `CMAKE_OSX_ARCHITECTURES` for an explicit Intel or universal build.

The application lands in **`../build_macos/bin`**. Launch it to verify:

```bash
../build_macos/bin/Bforartists.app/Contents/MacOS/Bforartists
```

---

## 4. GPU rendering (Metal)

GPU rendering on macOS uses **Metal** and needs **no extra build steps** — the kernels are compiled at runtime. There is nothing to install for Cycles GPU support on macOS.

> ℹ️ CUDA, OptiX and HIP are **Nvidia/AMD Linux/Windows only** — they are not part of the macOS build.

---

## 5. Package it

### Zip / app bundle

The release is the `Bforartists.app` bundle. Compress it for distribution:

```bash
ditto -c -k --sequesterRsrc --keepParent Bforartists.app Bforartists-#.#.#-macOS.zip
```

> 🍎 Intel builds should be labelled clearly (e.g. `-macOS-x86_64`) to distinguish them from Apple Silicon builds.

---

## 6. Signing & notarization

For a public download that opens without Gatekeeper warnings, the app should be **code-signed** with an Apple Developer ID and **notarized**. This requires an Apple Developer account.

```bash
codesign --deep --force --options runtime \
  --sign "Developer ID Application: <Your Name> (<TEAMID>)" Bforartists.app

xcrun notarytool submit Bforartists-#.#.#-macOS.zip \
  --apple-id "<apple-id>" --team-id "<TEAMID>" --password "<app-specific-password>" --wait
```

> ⚠️ If the app is not notarized, users must right-click → **Open** to bypass Gatekeeper, or clear the quarantine attribute manually.

---

## Related

- 📦 [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) — the overall release checklist
- 🏗️ [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists) — build hub and `make` targets
- 🐧 [Building Linux Packages](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Packages)
- 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting)
