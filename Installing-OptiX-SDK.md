# Installing the OptiX SDK (Linux)

> 🟦 Install Nvidia's OptiX SDK to build the Cycles OptiX kernels.

---

## Which version?

Bforartists uses OptiX **8.0.0**, which is also the minimum the Cycles build accepts.

- Official pin: `OPTIX_VERSION 8.0.0` in `build_files/buildbot/config/blender_version.cmake`
- Build minimum: `find_package(OptiX 8.0.0)` in `intern/cycles/CMakeLists.txt`

---

## Install (Linux)

1. Download the OptiX SDK for Linux from Nvidia: https://developer.nvidia.com/optix/downloads
   - Legacy versions (including 8.0.x): https://developer.nvidia.com/designworks/optix/downloads/legacy
2. Open a terminal in the download folder.
3. Make the self-extracting script executable and run it:

```bash
chmod +x ./NVIDIA-OptiX-SDK-8.0.0-linux64-x86_64.sh
sudo ./NVIDIA-OptiX-SDK-8.0.0-linux64-x86_64.sh --prefix=/usr/local --include-subdir --skip-license
```

4. Supply the SDK to the build:

```bash
BUILD_CMAKE_ARGS="-DOPTIX_ROOT_DIR=/usr/local/NVIDIA-OptiX-SDK-8.0.0-linux64-x86_64" make release
```

`OPTIX_ROOT_DIR` can also be set as an environment variable.

---

## Enable OptiX in the build

OptiX requires CUDA to be set up first. Then enable it and point at the SDK:

```
WITH_CYCLES_DEVICE_OPTIX=ON
OPTIX_ROOT_DIR=/path/to/NVIDIA-OptiX-SDK-8.x.x
```

`OPTIX_ROOT_DIR` can also be set as an environment variable, or passed through `BUILD_CMAKE_ARGS`.

> 📖 Matches the [Blender Developer Handbook — OptiX](https://developer.blender.org/docs/handbook/building_blender/cycles_gpu_binaries/#optix), which specifies **OptiX SDK 8.0 or newer** for Windows and Linux.

---

## Related

- ⚙️ [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup)
- 🟩 [Installing the CUDA Toolkit](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-Toolkit)
- 🟥 [Installing the HIP SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-HIP-SDK)
- 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting)
