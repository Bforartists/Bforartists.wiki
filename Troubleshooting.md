# Troubleshooting

> 🔧 **Common problems when building and maintaining Bforartists — and how to fix them.**

This page gathers the recurring issues from the build, GPU, theme and merge guides.

---

## 🏗️ Build / compile failures

Compilation errors are usually explicit, but sometimes they are a **chain** of issues. Fixing the first warning often cascades the rest away.

- **Dirty submodules** are the most common cause of confusing build breakage. Hard-reset them:

  ```bash
  git submodule foreach --recursive git reset --hard
  git submodule foreach --recursive git clean -fd
  git submodule foreach --recursive git checkout main
  git submodule foreach git pull --rebase origin main
  ```

- **Build solutions from another clone** can make CMake fail. Delete the stale build folder and reconfigure.
- If things get too messy, abort and restart the merge, then `git reset --hard` and `git clean -fd`.

> 💡 Install [Ninja](https://ninja-build.org/) and use `make ninja debug` for faster multi-threaded builds.

---

## 📦 LFS pointer errors (404 / "Object does not exist on the server")

Large files (icons, splash screens, `.blend` assets) are stored in **Git LFS**. A dual-remote (Bforartists + Blender) setup commonly trips over missing LFS pointers.

- Fetch and check out LFS from **both** remotes, Blender first, then Bforartists:

  ```bash
  git lfs fetch --all
  git lfs fetch blender
  git lfs fetch origin
  git lfs checkout blender
  git lfs checkout origin
  ```

- If checkout is blocked by missing LFS, temporarily skip smudge, force checkout, then re-enable:

  ```bash
  git lfs install --skip-smudge
  git checkout -b main remotes/blender/main --force
  git lfs install --force
  ```

- Verify everything is consistent:

  ```bash
  git lfs fsck
  git lfs ls-files
  ```

> Full detail is in [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists).

---

## 🎨 Theme problems

- **Never hand-edit or hand-merge theme files** — always regenerate them.
- If the build fails on theme code, revert `user_default_theme.c` to the incoming Blender version, compile, then regenerate the theme from `Bforartists.xml`.

See [Changing the Default Theme](https://github.com/Bforartists/Bforartists/wiki/How-to-Change-the-Default-Theme).

---

## 🟥 HIP / GPU issues

- **Windows HIP**: install to a path **without spaces** (e.g. `C:\ROCm`) — this is critical. `perl` is required by the HIP compiler; install it via [Scoop](https://scoop.sh/). See [Installing the HIP SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-HIP-SDK).
- **Cycles GPU build**: make sure the toolkit `*_ROOT_DIR` (e.g. `OPTIX_ROOT_DIR`) is passed to `make`.
- **CUDA vs new GCC**: very new GCC versions may not be compatible with the CUDA toolkit. Build with an older GCC: `make CC=gcc-12 CPP=g++-12 CXX=g++-12 LD=g++-12`.
- **CUDA + AddressSanitizer**: ASAN interferes with CUDA and can cause errors on initialization. Set `WITH_COMPILER_ASAN=OFF` for debug builds.
- **Intel oneAPI / OCLOC**: set `OCLOC_INSTALL_DIR` to the **`bin`** folder (not the version root) — or place `ocloc` in `<libdir>\win64_vc15\dpcpp\lib\ocloc` — and enable `WITH_CYCLES_DEVICE_ONEAPI` + `WITH_CYCLES_ONEAPI_BINARIES`. See [Installing the Intel oneAPI OCLOC](https://github.com/Bforartists/Bforartists/wiki/Installing-OCLOC-oneAPI).
- **Toolkit versions**: official builds use CUDA 13.4.1 (12.9.1 also built), HIP 7.2 Linux / 7.1 Windows, OptiX 8.0.0 and OCLOC 101.8424. See [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup).

See [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup).

---

## 🔀 Merge conflicts

- Resolve with a **bias toward Bforartists (HEAD)** for interface-related files.
- `space_3dview.py`, `rna_nodetree.cc` and theme files are the usual troublemakers — use a **snapshot comparison** against last week's Blender backup and splice changes in manually.
- See the full workflow in [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists).

---

## 🖱️ The build launches but the UI is broken

Usually a typo in interface Python code, or a **missing/legacy property or operator** that survived a merge. Compare against the Blender backup with a diff tool (e.g. [Meld](https://meldmerge.org/)) and fix the offending file.

---

## Still stuck?

- 🗄️ Older environments: [Archived](https://github.com/Bforartists/Bforartists/wiki/Archived-Building-on-Debian-10-with-CUDA-and-OptiX) build guides
- 🐛 [Bug Reporting Guide](https://github.com/Bforartists/Bforartists/wiki/Bug-reporting-guide)
- 💬 Ask in GitHub Discussions on the main repository
