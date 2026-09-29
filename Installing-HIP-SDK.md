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

1. Download the HIP SDK installer from AMD: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html
2. Double-click the installer.
3. Set the install location to a path **without spaces** (for example `C:\ROCm`) — **very important**.
4. Install [Scoop](https://scoop.sh/) (needed to install `perl`, which the HIP compiler requires), using PowerShell:

```pwsh
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

5. Install perl:

```pwsh
scoop install perl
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
