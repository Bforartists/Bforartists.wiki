1. Sign-in and download the self-extractable script from Nvidia's website  
https://developer.nvidia.com/optix/downloads/7.3.0/linux64

2. Open a terminal where you downloaded the script

3. Make the install script executable
```
chmod +x ./NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64.sh
```

4. Run the script
```
sudo ./NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64.sh --prefix=/usr/local --include-subdir --skip-license
```

5. Now you can supply path to OptiX include directory when building
```
BUILD_CMAKE_ARGS="-DOPTIX_INCLUDE_DIR=/usr/local/NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64/include" make release
```

