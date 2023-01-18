1. Download Nvidia's CUDA run file
```
wget https://developer.download.nvidia.com/compute/cuda/11.4.1/local_installers/cuda_11.4.1_470.57.02_linux.run
```

2. Install CUDA toolkit using the run file
```
sudo sh cuda_11.4.1_470.57.02_linux.run --silent --no-drm --no-opengl-libs --toolkit --override
```

Note: CUDA 11.4.1 is the minimum CUDA version that supports GCC 11,
it is also the same version used by official Blender release builds as of 18 Jan 2023, you can check current version used by Blender [here](https://developer.blender.org/diffusion/B/browse/master/build_files/config/pipeline_config.yaml$55)