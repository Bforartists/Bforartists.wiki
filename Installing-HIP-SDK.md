# Installing the HIP SDK (ROCm)

> 🟥 Install AMD's HIP SDK (ROCm) to build the Cycles HIP kernels. No GPU driver required.

Bforartists compiles the Cycles HIP kernels with AMD's HIP SDK (ROCm). You do **not** need an AMD GPU or the kernel driver to build.

---

## Which version?

| Platform | Version |
|----------|---------|
| Linux (official pin) | **7.2.x** (`RELEASE_HIP_UNIX_VERSION 7.2`) |
| Windows (official pin) | **7.1.x** (`RELEASE_HIP_WINDOWS_VERSION 7.1`) |
| Minimum required by the Cycles build | **6.0** |
| Latest upstream ROCm | 7.2.4 |

Source of truth: `build_files/buildbot/config/blender_version.cmake` (`HIP_VERSION`) and `build_files/build_environment/cmake/versions.cmake` (`RELEASE_HIP_*_VERSION`).

> 💡 Skip the GPU driver (`amdgpu-dkms`). It is not needed to compile, and skipping it is best in Docker, VMs or cloud builds.

---

## Linux — Ubuntu (apt)

Register the ROCm repository (example: Ubuntu 24.04, ROCm 7.2.4):

```bash
wget https://repo.radeon.com/amdgpu-install/7.2.4/ubuntu/noble/amdgpu-install_7.2.4.70204-1_all.deb
sudo apt install ./amdgpu-install_7.2.4.70204-1_all.deb
sudo apt update
```

Install ROCm/HIP, skipping the kernel driver:

```bash
sudo amdgpu-install --usecase=rocm --no-dkms
```

Add your user to the render/video groups and expose the libraries:

```bash
sudo usermod -a -G render,video $LOGNAME
sudo tee --append /etc/ld.so.conf.d/rocm.conf <<EOF
/opt/rocm/lib
/opt/rocm/lib64
EOF
sudo ldconfig
```

---

## Linux — Fedora / RHEL / Rocky (dnf)

Add the ROCm repository. Use `rhel8` for EL8 / Rocky 8, and `rhel9` for EL9 / Rocky 9 / RHEL 9:

```bash
ver=7.2.4
sudo tee --append /etc/yum.repos.d/rocm.repo <<EOF
[ROCm-$ver]
name=ROCm$ver
baseurl=https://repo.radeon.com/rocm/rhel9/$ver/main
enabled=1
priority=50
gpgcheck=1
gpgkey=https://repo.radeon.com/rocm/rocm.gpg.key
EOF
sudo yum clean all
```

Install the SDK and expose the libraries:

```bash
sudo yum install rocm-hip-sdk
sudo tee --append /etc/ld.so.conf.d/rocm.conf <<EOF
/opt/rocm/lib
/opt/rocm/lib64
EOF
sudo ldconfig
```

> ℹ️ ROCm officially targets RHEL / Rocky and Ubuntu. On Fedora, prefer installing ROCm inside a supported container.

---

## Windows

### 1. Check an existing HIP compiler first

If HIP is already installed, confirm the compiler and version before reinstalling:

```pwsh
hipcc --version
```

### 2. Download and install the HIP SDK

1. Download the HIP SDK installer from AMD: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html
2. Download the AMD **HIP-RT** optimized SDK as well (for hardware ray tracing): https://gpuopen.com/hiprt/
3. Extract/install to a path whose folder name has **no spaces** — for example `C:\AMD\hip` or `C:\ROCm`.

### 3. Set the environment variables

Add the HIP `bin` folder to the **user** `PATH`:

```
PATH = C:\AMD\hip\bin
```

Add the following **system** variables (adapt the path to your install):

```
HIP_PATH    = C:\AMD\hip\
HIP_PATH_64 = C:\AMD\hip\
Path        = C:\AMD\hip\bin\
```

### 4. Install perl (required by the HIP compiler)

Install [Scoop](https://scoop.sh/), then `perl`:

```pwsh
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
scoop install perl
```

> ⚠️ The spaces-in-path rule and the `perl` requirement are the two things that most often break a Windows HIP build.

---

## Enable HIP in the build

HIP kernels are controlled by:

```
WITH_CYCLES_HIP_BINARIES=ON
WITH_CYCLES_DEVICE_HIPRT=ON   # hardware ray tracing (see HIP-RT below)
```

To speed up the build, restrict `CYCLES_HIP_BINARIES_ARCH` to only your GPU's architecture (see the [LLVM AMDGPU processor list](https://llvm.org/docs/AMDGPUUsage.html#processors)). The default list is broad (`gfx1010 … gfx1201`).

> 📖 The [Blender Developer Handbook — AMD](https://developer.blender.org/docs/handbook/building_blender/cycles_gpu_binaries/#amd) documents the same flags. For its buildbot Rocky Linux example it uses a ROCm 6.1.3 repo with `hipcc hip-devel rocm-llvm rocm-core rocm-device-libs`; Bforartists pins newer HIP (7.2 Linux / 7.1 Windows), so prefer the version table above.

---

## HIP-RT (hardware ray tracing) — a separate SDK

**HIP-RT is *not* bundled with the ROCm / HIP SDK.** It is a separate ray-tracing library published by AMD on GPUOpen, with its own licence, that *depends on* HIP (ROCm 5.7+).

- Download: https://gpuopen.com/hiprt/ (latest: v3.0.9ba63f3, Aug 2025)
- Source: https://github.com/GPUOpen-LibrariesAndSDKs/HIPRT

In the Bforartists build:

- The release config enables it: `WITH_CYCLES_DEVICE_HIPRT = ON`.
- The **build environment fetches and builds HIP-RT automatically** (`build_files/build_environment/cmake/hiprt.cmake`, pinned commit + the `hiprt_rocm7_support.diff` patch), so `make deps` users don't need to do anything.
- When building against **precompiled libraries**, point the build at the SDK if it isn't found. `FindHIPRT.cmake` searches, in order: `HIPRT_ROOT_DIR` → `$ENV{HIPRT_ROOT_DIR}` → `$ENV{HIP_PATH}` → `/opt/lib/hiprt`.

```bash
BUILD_CMAKE_ARGS="-DHIPRT_ROOT_DIR=/path/to/hiprt" make release
```

---

## Compiler / toolchain notes

- The Cycles build requires HIP **6.0.0 or newer** (`intern/cycles/cmake/external_libs.cmake`).
- CMake locates HIP via `HIP_ROOT_DIR`, `$ENV{HIP_PATH}`, `/opt/rocm` (Linux) or `C:/Program Files/AMD/ROCm/*` (Windows) — see `build_files/cmake/Modules/FindHIP.cmake`.
- To point the build at a specific install, pass `-DHIP_ROOT_DIR=...` via `BUILD_CMAKE_ARGS`.
- A known workaround for HIP `6.1.40252` lives in `intern/cycles/kernel/device/hip/CMakeLists.txt`.

---

## Related

- ⚙️ [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup)
- 🟩 [Installing the CUDA Toolkit](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-Toolkit)
- 🟦 [Installing the OptiX SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-OptiX-SDK)
- 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting)
