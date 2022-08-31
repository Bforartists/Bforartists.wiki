1. Sign-in and download the self-extractable script from Nvidia's website
https://developer.nvidia.com/optix/downloads/7.3.0/linux64

2. Open a terminal where you downloaded the script

3. Make the install script executable
`chmod +x ./NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64.sh`

4. Run the script `./NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64.sh --skip-license --include-subdir --prefix=$HOME`

5. You should find a new folder named "NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64" in your home directory
![image](https://user-images.githubusercontent.com/25552173/178088914-4669cc95-8688-493a-85fe-71e5001d83c8.png)

6. Now you can set `OPTIX_ROOT_DIR` environment variable, or copy the path of the "include" sub-folder to `OPTIX_INCLUDE_DIR` in CMake cache  
or supply via command line when building with make `make ninja release BUILD_CMAKE_ARGS=-DOPTIX_INCLUDE_DIR="~/NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64/include"`
![image](https://user-images.githubusercontent.com/25552173/178089001-f4c83ad4-3291-4b7d-8f61-49b8d3e9e842.png)

