Steps marked with * usually only need to be done once

## Install packages*
```
sudo dnf update
sudo dnf install scl-utils gcc-toolset-11 bash python3 libSM
sudo dnf install jack-audio-connection-kit-devel pulseaudio-libs-devel
sudo dnf --enablerepo=powertools install libstdc++-static
sudo dnf install gcc gcc-c++ git subversion make cmake mesa-libGL-devel mesa-libEGL-devel libX11-devel libXxf86vm-devel libXi-devel libXcursor-devel libXrandr-devel libXinerama-devel
sudo dnf install wayland-devel wayland-protocols-devel libxkbcommon-devel dbus-devel kernel-headers
```

## Install CUDA*
Follow this [guide](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Linux)

## Install OptiX*
Follow this [guide](https://github.com/Bforartists/Bforartists/wiki/Install-OptiX-7.3-on-Linux)

## Install HIP*
Follow this [guide](https://github.com/Bforartists/Bforartists/wiki/Install-HIP-5.3.2-Compiler-Linux#rocky-8)

## Download sources*
```
mkdir ~/bfa-git
cd ~/bfa-git
git clone https://github.com/Bforartists/Bforartists.git
```

## Download libraries*
```
mkdir ~/bfa-git/lib
cd ~/bfa-git/lib
svn checkout https://svn.blender.org/svnroot/bf-blender/trunk/lib/linux_x86_64_glibc_228
```

## Update and build a release with path to OptiX supplied
```
scl enable gcc-toolset-11 bash
cd ~/bfa-git/Bforartists
make update
BUILD_CMAKE_ARGS="-DOPTIX_ROOT_DIR=/usr/local/NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64" make release
```
you can also now define OPTIX_ROOT_DIR as an environment variable as of https://projects.blender.org/blender/blender/pulls/111928  
Note: you can add `source scl_source enable gcc-toolset-11` to your `~/.bash_profile` to avoid running `scl enable gcc-toolset-11 bash` every time before compiling

Tip: you can increase number of parallel oneAPI compilers using this CMake variable `SYCL_OFFLINE_COMPILER_PARALLEL_JOBS`, default is 1, (hopefully increasing that number makes compilation faster, but takes much more ram from 8 to 12 GB according to Blender/Intel developers, relevant CMakeLists line <https://github.com/blender/blender/blob/7f81d18ffecabffc7dc000117230631e6f433eae/intern/cycles/kernel/CMakeLists.txt#L729>)

## Create a .tar.gz package
```
cd ~/bfa-git/build_linux_release
cpack -G TGZ
```
or .zip
```
cpack -G ZIP
```