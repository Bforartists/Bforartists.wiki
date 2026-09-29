> 🗄️ *Archived. Formerly titled `*ARCHIVED*: Building on Debian 10 with CUDA and Optix (no Nvidia GPU needed)`.*

# Make sure you have enough storage in both home and root partitions
1.8 GB source + 4 GB SVN libraries and tests + 4 GB build folder (about double for debug build) + ~100 MB CUDA and Optix


# Setup GCC-9.3.0

1. Download GCC 9.3.0  
https://ftp.gnu.org/gnu/gcc/gcc-9.3.0/gcc-9.3.0.tar.xz

2. Install GCC dependencies  
cd to GCC source and execute
`./contrib/download_prerequisites`

3. Compile and install GCC
```
cd ~/Downloads
mkdir build
cd build

../gcc-9.3.0/configure \
    --prefix=/usr/gcc-9.3.0 \
    --enable-languages=c,c++ \
    --disable-libquadmath \
    --disable-libquadmath-support \
    --disable-werror \
    --disable-bootstrap \
    --enable-gold \
    --disable-multilib
 
make
sudo make install

export LD_LIBRARY_PATH=/usr/gcc-9.3.0/lib64:$LD_LIBRARY_PATH


sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-8 10
sudo update-alternatives --install /usr/bin/gcc gcc /usr/gcc-9.3.0/bin/gcc 20

sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-8 10
sudo update-alternatives --install /usr/bin/g++ g++ /usr/gcc-9.3.0/bin/g++ 20


sudo update-alternatives --set cc /usr/bin/gcc
sudo update-alternatives --set c++ /usr/bin/g++
```



# Setup CUDA (toolkit only doesn't require an Nvidia GPU)
Instructions adapted from: https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html

1. Install repository meta-data:

`sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/debian10/x86_64/ /"`  

if you get command not found error for add-apt-repository

`sudo apt-get install software-properties-common`  


2. Installing the CUDA public GPG key

`sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/debian10/x86_64/7fa2af80.pub`  


3. Enable the contrib repository:

`sudo add-apt-repository contrib`  


4. Update the Apt repository cache

`sudo apt-get update`  


5. Install CUDA (toolkit only without display driver)

`sudo apt-get -y install cuda-toolkit-11-1`  


# Setup Optix SDK 7.1 (Doesn't require Nvidia GPU to compile BFA/Blender)

1. Download Optix SDK

https://developer.nvidia.com/designworks/optix/downloads/7.1.0/linux64


2. Navigate to where you downloaded the .sh file (e.g ~/Downloads)

`cd ~/Downloads` 


3. Extract the SDK

`chmod +x NVIDIA-OptiX-SDK-7.1.0-linux64-x86_64.sh`  

`./NVIDIA-OptiX-SDK-7.1.0-linux64-x86_64.sh`  

`sudo cp -R NVIDIA-OptiX-SDK-7.1.0-linux64-x86_64 /usr/local/`  


set CMAKE OPTIX\_INCLUDE\_DIR option to /usr/local/NVIDIA-OptiX-SDK-7.1.0-linux64-x86_64/include

1. Update the Apt repository cache

`sudo apt-get update`  


2. Install dependencies

`sudo apt-get install build-essential git subversion cmake libx11-dev libxxf86vm-dev libxcursor-dev libxi-dev libxrandr-dev libxinerama-dev libglew-dev libpulse-dev libjack-jackd2-dev`  


3. Clone Bforartists' GitHub repository:

`mkdir ~/bforartists-git`  

`cd ~/bforartists-git`  

`git clone https://github.com/Bforartists/Bforartists.git`  


4. Download precompiled libraries

`mkdir ~/bforartists-git/lib`  

`cd ~/bforartists-git/lib`  

`svn checkout https://svn.blender.org/svnroot/bf-blender/trunk/lib/linux_centos7_x86_64`  


5. Compile Bforartists with CUDA and OPTIX

`cd ~/bforartists-git/Bforartists`  

`make release`  
