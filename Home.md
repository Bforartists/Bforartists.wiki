# Bforartists Developer Wiki

> **Building, packaging and maintaining the artist-friendly fork of Blender**

This wiki is for **developers and maintainers**. It collects what you need to download, compile, package and maintain Bforartists. For user-facing documentation, see the [Bforartists website](https://www.bforartists.de).

> 📸 **SCREENSHOT NEEDED:** Bforartists viewport with the developer build running (About screen showing the version).

---

## 🚀 Quick Links

| Section | Start here |
|---------|------------|
| 🧭 **Developer Quick Start** | [Set up your environment and reach a first build](https://github.com/Bforartists/Bforartists/wiki/Developer-Quick-Start) |
| 🚀 **Become a Developer** | [Register, get access, land your first pull request](https://github.com/Bforartists/Bforartists/wiki/Become-a-Developer) |
| 🧠 **Git Workflow & Know-How** | [Branches, commits, PR titles, labels and commands](https://github.com/Bforartists/Bforartists/wiki/Git-Workflow) |
| 🏗️ **Building Bforartists** | [Build hub: platforms, `make` targets, build flow](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists) |
| 🧰 **Dependencies & GPU Setup** | [Choose and install CUDA / HIP / OptiX](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup) |
| 🚀 **Releasing Bforartists** | [The master release checklist](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) |
| 🔧 **Troubleshooting** | [Common build, LFS and merge problems](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) |

---

## 🖥️ Build Matrix

| Platform | Guide | Notes |
|----------|-------|-------|
| 🪟 **Windows 10 / 11** | [Building Bforartists on Windows](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-Windows) | Joint Bforartists + Blender development environment |
| 🐧 **Linux** | [Building Linux Packages](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Packages) | `.deb`, `.tar.xz` and `.AppImage` packaging |
| 🍎 **macOS** | [Building Bforartists on macOS](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-macOS) | Intel / Apple Silicon release build |
| 🐧 **Rocky 8 / RHEL** | [Building on Rocky8 Linux](https://github.com/Bforartists/Bforartists/wiki/Building-a-Bforartists-(or-Blender)-3.5-release-build-on-Rocky8-Linux) | Package install and release build |
| ⚙️ **GPU backends** | [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup) | CUDA 13.4.1 / 12.9.1, HIP SDK 7.2 / 7.1, OptiX 8.0.0, oneAPI OCLOC 101.8424 |

> 💡 New here? Read the [Developer Quick Start](https://github.com/Bforartists/Bforartists/wiki/Developer-Quick-Start) first, then follow the guide for your platform.

---

## 📖 Wiki Contents

### 🚀 Getting Started

| Page | Description |
|------|-------------|
| 🧭 [Developer Quick Start](https://github.com/Bforartists/Bforartists/wiki/Developer-Quick-Start) | Prerequisites and the fastest route to a running build |
| 🏗️ [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists) | Build hub: platform matrix, `make` targets and build flow |
| 🧰 [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup) | Which CUDA / HIP / OptiX version to install, and where |

### 🏗️ Building

| Page | Description |
|------|-------------|
| 🪟 [Building Bforartists on Windows](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-Windows) | Joint Bforartists and Blender dev environment on Windows |
| 🐧 [Building on Rocky8 Linux](https://github.com/Bforartists/Bforartists/wiki/Building-a-Bforartists-(or-Blender)-3.5-release-build-on-Rocky8-Linux) | Package install and release build on Rocky8 / RHEL |
| 🎨 [Adding & Designing Icons](https://github.com/Bforartists/Bforartists/wiki/Adding-Icons) | Design an SVG icon and register it in the build |
| 📜 [Batch Script Rendering (Windows)](https://github.com/Bforartists/Bforartists/wiki/Batch-Script-Rendering-Windows) | Render multiple files and scenes from a `.bat` script |

### ⚙️ GPU & Dependencies

| Page | Description |
|------|-------------|
| 🟩 [Installing the CUDA Toolkit](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-Toolkit) | CUDA toolkit only — no driver, no Nvidia GPU needed |
| 🟥 [Installing the HIP SDK (ROCm)](https://github.com/Bforartists/Bforartists/wiki/Installing-HIP-SDK) | AMD HIP SDK on Ubuntu, Fedora/RHEL/Rocky and Windows |
| 🟦 [Installing the OptiX SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-OptiX-SDK) | OptiX SDK installation on Linux |
| 🔵 [Installing the Intel oneAPI OCLOC](https://github.com/Bforartists/Bforartists/wiki/Installing-OCLOC-oneAPI) | Intel oneAPI offline compiler for Cycles oneAPI binaries |

### 📦 Packaging & Release

| Page | Description |
|------|-------------|
| 🚀 [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) | The master release checklist (version, notes, GitHub, website) |
| 🐧 [Building Linux Packages](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Packages) | Build the `.deb`, `.tar.xz` and `.AppImage` |
| 🍎 [Building Bforartists on macOS](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-macOS) | Intel / Apple Silicon macOS build |
| 📦 [Updating the Flatpak](https://github.com/Bforartists/Bforartists/wiki/Updating-the-Flatpak) | Publish a release to Flathub |
| 🪟 [MSIX for the Windows Store](https://github.com/Bforartists/Bforartists/wiki/How-to-create-a-.msix-file-for-the-Windows-Store) | Create a `.msix` package for the Windows Store |
| 📚 [Preparing Documentation for a Release](https://github.com/Bforartists/Bforartists/wiki/How-to-prepare-documentation-for-a-release) | Freeze, compile and upload release documentation |

### 🔧 Maintenance

| Page | Description |
|------|-------------|
| 🔀 [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists) | Automated weekly merge of upstream Blender (script + conflict resolution) |
| 📝 [Weekly Reports & Documentation](https://github.com/Bforartists/Bforartists/wiki/Weekly-Reports) | Generate the weekly changelog, take screenshots, and know what to document |
| 🎨 [Compiling Theme Changes](https://github.com/Bforartists/Bforartists/wiki/Compiling-Theme-Changes) | Change the default theme and regenerate the preset and factory theme |
| 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) | Build failures, LFS pointers, merge and theme conflicts |

### 🤝 Contributing & Community

| Page | Description |
|------|-------------|
| 🚀 [Become a Developer](https://github.com/Bforartists/Bforartists/wiki/Become-a-Developer) | Register, welcome package, repositories and the task workflow |
| 🧠 [Git Workflow & Know-How](https://github.com/Bforartists/Bforartists/wiki/Git-Workflow) | Gitflow, commit/PR titles, type labels and command reference |
| 🤝 [Contributing](https://github.com/Bforartists/Bforartists/wiki/Contributing) | How to get involved, report bugs and be credited |
| 📜 [Development Guide of Conduct, Rules and Guidelines](https://github.com/Bforartists/Bforartists/wiki/Development-Guide-of-Conduct,-Rules-and-Guidelines) | Community rules for contributors |
| 🐛 [Bug Reporting Guide](https://github.com/Bforartists/Bforartists/wiki/Bug-reporting-guide) | What to include in a bug report |
| 🏅 [Credits Page](https://github.com/Bforartists/Bforartists/wiki/Bforartists-Credits-page) | Everyone who has contributed |

### 🗄️ Archived

| Page | Description |
|------|-------------|
| 🗄️ [Manual Blender merge workflow](https://github.com/Bforartists/Bforartists/wiki/Archived-Manual-Blender-Merge) | Legacy step-by-step merge (superseded by the script) |
| 🗄️ [Building on Debian 10 with CUDA and OptiX](https://github.com/Bforartists/Bforartists/wiki/Archived-Building-on-Debian-10-with-CUDA-and-OptiX) | Archived build instructions |
| 🗄️ [Installing CUDA 11.1 Toolkit (Ubuntu 20.04)](https://github.com/Bforartists/Bforartists/wiki/Archived-Installing-CUDA-11.1-Toolkit-Ubuntu-20.04) | Archived CUDA toolkit install |

---

## 📊 Quick Stats

| Metric | Value |
|--------|-------|
| 📄 Wiki pages | 32 |
| 🖥️ Documented build platforms | 3 (Windows, Linux, macOS) |
| 📦 Release targets | 5 (Windows installer/ZIP/MSIX, Linux deb/tar/AppImage, macOS, Flatpak) |
| ⚙️ GPU backends | 4 (CUDA, HIP, OptiX, oneAPI) |
| 🔀 Merge cadence | Recommended at least once a week |

---

# Support Links

## Tutorials
https://www.bforartists.de/tutorials/

## FAQ
https://www.bforartists.de/faq-2/

## Developer FAQ
https://www.bforartists.de/developer-faq/

## Developer Docs
Some extra documentation for development.
https://www.bforartists.de/developer-docs/

## Plugin Database
https://www.bforartists.de/plugin-database/

## Credits Page
You are a part of this!
https://www.bforartists.de/credits-page-bforartists/

## Migrate Settings and Addons from Blender
Coming in from Blender? Follow these tips:
https://www.bforartists.de/migrate-settings-and-addons-from-blender/

## Press Kit
Want to make some noise? Check here:
https://www.bforartists.de/press-kit/

## Reference Manual
The complete GUI manual in PDF format can be found here:
https://www.bforartists.de/bforartists-2-reference-manual/

## Get Involved
If you'd like to be a part of the project, you can! Here's how.
https://www.bforartists.de/get-involved/
