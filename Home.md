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
| 🔧 **Troubleshooting** | [Common build, LFS and merge problems](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) |

---

## 🖥️ Build Matrix

| Platform | Guide | Notes |
|----------|-------|-------|
| 🪟 **Windows 10 / 11** | [Building Bforartists on Windows](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-Windows) | Joint Bforartists + Blender development environment |
| 🐧 **Rocky 8 / RHEL** | [Building on Rocky8 Linux](https://github.com/Bforartists/Bforartists/wiki/Building-a-Bforartists-(or-Blender)-3.5-release-build-on-Rocky8-Linux) | Release build with CUDA, OptiX and HIP |
| ⚙️ **GPU backends** | [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup) | CUDA 11.4.1 / 12.8, HIP SDK 5.3.2 / 6.4.3, OptiX 7.3 |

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
| 🎨 [Changing the Default Theme](https://github.com/Bforartists/Bforartists/wiki/How-to-Change-the-Default-Theme) | Recompile the default theme preset safely |
| 📜 [Batch Script Rendering (Windows)](https://github.com/Bforartists/Bforartists/wiki/Batch-Script-Rendering-Windows) | Render multiple files and scenes from a `.bat` script |

### ⚙️ GPU & Dependencies

| Page | Description |
|------|-------------|
| 🟩 [CUDA 11.4.1 Toolkit (Linux)](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Linux) | CUDA toolkit only — no driver, no Nvidia GPU needed |
| 🟩 [CUDA 11.4.1 Toolkit (Windows)](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Windows) | CUDA toolkit only — no driver, no Nvidia GPU needed |
| 🟩 [CUDA 12.8 (Ubuntu 24.04)](https://github.com/Bforartists/Bforartists/wiki/How-to-install-CUDA-12.8-on-Ubuntu-24.04) | Install CUDA 12.8 on Ubuntu 24.04 |
| 🟥 [HIP SDK 5.3.2 (Fedora Linux 38)](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-5.3.2-Fedora-Linux-38) | AMD HIP SDK on Fedora 38 |
| 🟥 [HIP SDK 6.4.3 (Ubuntu 24.04)](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-6.4.3-on-Ubuntu-24.04) | AMD HIP SDK on Ubuntu 24.04 |
| 🟥 [HIP 5.3.2 Compiler (Linux)](https://github.com/Bforartists/Bforartists/wiki/Install-HIP-5.3.2-Compiler-Linux) | HIP compiler instructions and notes |
| 🪟 [HIP SDK on Windows](https://github.com/Bforartists/Bforartists/wiki/How-to-install-HIP-SDK-on-Windows) | Windows HIP SDK install and common pitfalls |
| 🟦 [OptiX 7.3 (Linux)](https://github.com/Bforartists/Bforartists/wiki/Install-OptiX-7.3-on-Linux) | OptiX SDK installation on Linux |

### 📦 Packaging & Release

| Page | Description |
|------|-------------|
| 📦 [AppImage on Linux](https://github.com/Bforartists/Bforartists/wiki/How-to-create-an-AppImage-on-Linux) | Build an AppImage from a release tarball |
| 🪟 [MSIX for the Windows Store](https://github.com/Bforartists/Bforartists/wiki/How-to-create-a-.msix-file-for-the-Windows-Store) | Create a `.msix` package for the Windows Store |
| 📚 [Preparing Documentation for a Release](https://github.com/Bforartists/Bforartists/wiki/How-to-prepare-documentation-for-a-release) | Freeze, compile and upload release documentation |

### 🔧 Maintenance

| Page | Description |
|------|-------------|
| 🔀 [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists) | Routine weekly merge workflow (the big one) |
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
| 🗄️ [Building on Debian 10 with CUDA and OptiX](https://github.com/Bforartists/Bforartists/wiki/Archived-Building-on-Debian-10-with-CUDA-and-OptiX) | Archived build instructions |
| 🗄️ [Installing CUDA 11.1 Toolkit (Ubuntu 20.04)](https://github.com/Bforartists/Bforartists/wiki/Archived-Installing-CUDA-11.1-Toolkit-Ubuntu-20.04) | Archived CUDA toolkit install |

---

## 📊 Quick Stats

| Metric | Value |
|--------|-------|
| 📄 Wiki pages | 29 |
| 🖥️ Documented build platforms | 2 (Windows, Rocky8 / RHEL Linux) |
| ⚙️ GPU backends | 3 (CUDA, HIP, OptiX) |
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
