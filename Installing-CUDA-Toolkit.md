# Installing the CUDA Toolkit

> 🟩 Install the CUDA **toolkit** (no GPU driver required) to build the Cycles CUDA render kernels.

Bforartists compiles the Cycles CUDA kernels with Nvidia's CUDA toolkit. You only need the **toolkit** — you do **not** need an Nvidia driver or a physical Nvidia GPU to build.

---

## Which version?

| Build | CUDA version |
|-------|--------------|
| Official release (buildbot default, Linux + Windows) | **13.4.1** |
| Also built and supported (buildbot) | **12.9.1** |
| Build-environment reference pin (`RELEASE_CUDA_VERSION`) | 12.8 |
| Latest upstream | 13.4.2 |

Both CUDA **12** and **13** are tested by the Cycles build system.

Source of truth in the repository:
- `build_files/buildbot/config/blender_version.cmake` — `CUDA12_VERSION`, `CUDA13_VERSION`, `DEFAULT_CUDA_MAJOR_VERSION`
- `build_files/build_environment/cmake/versions.cmake` — `RELEASE_CUDA_VERSION`

> 💡 The old `build_files/config/pipeline_config.yaml` page no longer lists toolkit versions. It now only holds buildbot **compiler** versions (`gcc`, `xcode`, `msvc`).

---

## Linux — toolkit only (runfile)

The runfile installer lets you install only the toolkit. The download URL pattern is:

```
https://developer.download.nvidia.com/compute/cuda/<VERSION>/local_installers/cuda_<VERSION>_<DRIVER>_linux.run
```

Example (CUDA 12.8):

```bash
wget https://developer.download.nvidia.com/compute/cuda/12.8.0/local_installers/cuda_12.8.0_570.86.10_linux.run
sudo sh cuda_12.8.0_570.86.10_linux.run --silent --no-drm --no-opengl-libs --toolkit --override
```

- `--toolkit` installs the toolkit only.
- `--no-drm` / `--no-opengl-libs` skip the driver and graphics libraries.

> 📥 Pick the exact filename for your version from the [CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive) (current: [CUDA 13.4.1](https://developer.nvidia.com/cuda-13-4-1-download-archive)).

---

## Ubuntu 24.04 — via apt

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-ubuntu2404.pin
sudo mv cuda-ubuntu2404.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/12.8.0/local_installers/cuda-repo-ubuntu2404-12-8-local_12.8.0-570.86.10-1_amd64.deb
sudo dpkg -i cuda-repo-ubuntu2404-12-8-local_12.8.0-570.86.10-1_amd64.deb
sudo cp /var/cuda-repo-ubuntu2404-12-8-local/cuda-*-keyring.gpg /usr/share/keyrings/
sudo apt-get update
sudo apt-get -y install cuda-toolkit-12-8
```

For 13.x, use the matching repo and `cuda-toolkit-13-x` package from the [CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive).

---

## Windows — toolkit only (installer)

1. Download the Windows installer for your version from the [CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive).
2. Run the installer and choose **Custom (Advanced)**.
3. **Uncheck the driver components** (leave the toolkit components checked).
4. Finish the install and reboot for good measure.

---

## Notes

- Match the build's compiler toolchain: official releases use **GCC 14.2** on Linux and **MSVC 2022** on Windows.
- Modern CUDA (12/13) no longer has the GLIBC / GCC-11 problems that affected CUDA 11.4.1 on Ubuntu 22.04.
- The toolkit is normally auto-detected. To point the build at a specific install, pass `-DCUDA_TOOLKIT_ROOT_DIR=...` via `BUILD_CMAKE_ARGS`, or set `CUDA_NVCC_EXECUTABLE`.

---

## Enable CUDA in the build

CUDA binaries are controlled by:

```
WITH_CYCLES_CUDA_BINARIES=ON
```

To speed up the build, restrict `CYCLES_CUDA_BINARIES_ARCH` to only the architecture of your own GPU (see the [CUDA GPU list](https://developer.nvidia.com/cuda-gpus)). The default list is broad (`sm_50 … sm_120`).

---

## Incompatible compilers

Very new GCC versions may not yet be compatible with the CUDA toolkit — for example, CUDA 12 was not initially compatible with GCC 13. Use an older GCC for the CUDA build:

```bash
make CC=gcc-12 CPP=g++-12 CXX=g++-12 LD=g++-12
```

---

## Debug builds

AddressSanitizer interferes with CUDA availability and can cause CUDA errors on initialization. Disable it for debug builds that use CUDA:

```
WITH_COMPILER_ASAN=OFF
```

---

## Cross-reference

The [Blender Developer Handbook — Cycles GPU binaries](https://developer.blender.org/docs/handbook/building_blender/cycles_gpu_binaries/#nvidia) documents the same `WITH_CYCLES_CUDA_BINARIES` flag and the compiler-compatibility caveat. Note the public handbook still lists "CUDA Toolkit 11 or 12"; the Bforartists source builds **12 and 13** (default major 13), so follow the version table above.

---

## Related

- ⚙️ [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup)
- 🟥 [Installing the HIP SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-HIP-SDK)
- 🟦 [Installing the OptiX SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-OptiX-SDK)
- 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting)
