1. Download Nvidia's CUDA run file
```
wget https://developer.download.nvidia.com/compute/cuda/11.4.1/local_installers/cuda_11.4.1_470.57.02_linux.run
```

2. Install CUDA toolkit using the run file
```
sudo sh cuda_11.4.1_470.57.02_linux.run --silent --no-drm --no-opengl-libs --toolkit --override
```

Note: CUDA 11.4.1 is the minimum CUDA version that supports GCC 11,
it is also the same version used by official Blender release builds as of 18 Jan 2023, you can check current version used by Blender [here](https://projects.blender.org/blender/blender/src/branch/main/build_files/config/pipeline_config.yaml)

## Important note on GCC 11 + Ubuntu 22.04 (and distributions with same GLIBC version, 2.35)
CUDA 11.4.1 has a problem with the GLIBC version and GCC 11 on Ubuntu 22 (and other distributions that have the same GLIBC version), so it is recommended to install a newer CUDA version when building on Ubuntu 22 (confirmed CUDA 11.5.1 fixes it), but it might drop support for some older Nvidia cards. 11.5.1 might or might not drop that many cards, newer versions drop more cards, 11.7 for example drops more cards.
more details: <https://devtalk.blender.org/t/cant-build-cuda-optix-kernels-opensuse/21263/4>

Here are the specific commands for CUDA 11.5.1:
```
wget https://developer.download.nvidia.com/compute/cuda/11.5.1/local_installers/cuda_11.5.1_495.29.05_linux.run
sudo sh cuda_11.5.1_495.29.05_linux.run --silent --no-drm --no-opengl-libs --toolkit --override

```

------

Note that for newer CUDA versions you can also have a look at the instructions at the Nvidia download page.

Here for example for Rocky Linux: https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Rocky&target_version=8&target_type=rpm_network