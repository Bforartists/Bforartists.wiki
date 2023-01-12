1. Download Nvidia's CUDA run file
```
wget https://developer.download.nvidia.com/compute/cuda/11.4.0/local_installers/cuda_11.4.0_470.42.01_linux.run
```

2. Install CUDA toolkit using the run file
```
sudo sh cuda_11.4.0_470.42.01_linux.run --silent --no-drm --no-opengl-libs --toolkit --override
```

3. Switch to GCC 10 (CUDA 11.4 does not support GCC 11)
```
sudo apt update
sudo apt install build-essential
sudo apt -y install gcc-10 g++-10
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-10 10
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-10 10
```

On a default Ubuntu 22 installation, your GCC version should now be 10.x.x (check via `gcc -v`)

if not please select GCC 10 and G++ 10 using these two commands (it will prompt you)
```
sudo update-alternatives --config gcc
sudo update-alternatives --config g++
```