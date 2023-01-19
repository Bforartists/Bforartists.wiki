Steps marked with * usually only need to be done once

## Install packages*
```
sudo dnf update
sudo dnf install scl-utils gcc-toolset-11 bash python3 libSM
sudo dnf --enablerepo=powertools install libstdc++-static
sudo dnf install gcc gcc-c++ git subversion make cmake mesa-libGL-devel mesa-libEGL-devel libX11-devel libXxf86vm-devel libXi-devel libXcursor-devel libXrandr-devel libXinerama-devel
sudo dnf install wayland-devel wayland-protocols-devel libxkbcommon-devel dbus-devel kernel-headers
```

## Install CUDA*
Follow this [guide](https://github.com/Bforartists/Bforartists/wiki/Installing-CUDA-11.4.1-Toolkit-only-(no-driver,-no-Nvidia-GPU-needed)-Linux)

## Install OptiX*
Follow this [guide](https://github.com/Bforartists/Bforartists/wiki/Install-OptiX-7.3-on-Linux)
## Install HIP (TODO)*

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

## Update and build a release with OptiX
```
scl enable gcc-toolset-11 bash
cd ~/bfa-git/Bforartists
make update
BUILD_CMAKE_ARGS="-DOPTIX_INCLUDE_DIR=/usr/local/NVIDIA-OptiX-SDK-7.3.0-linux64-x86_64/include" make release
```
Note: you can also add `source scl_source enable gcc-toolset-11` to your `~/.bash_profile` to avoid running `scl enable gcc-toolset-11 bash` every time before compiling

## Create a .tar.gz package
```
cd ~/bfa-git/build_linux_release
cpack -G TGZ
```
or .zip
```
cpack -G ZIP
```