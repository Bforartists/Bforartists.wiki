You only need three commands,
note that --no-dkms option in the 3rd command skips installation of GPU drivers, GPU drivers should not be needed to compile,
also not installing GPU drivers is best when you are compiling in a docker container or a virtual machine, cloud or so on
```
wget https://repo.radeon.com/amdgpu-install/22.10/ubuntu/focal/amdgpu-install_22.10.50100-1_all.deb
sudo apt-get install ./amdgpu-install_22.10.50100-1_all.deb
sudo amdgpu-install --usecase=rocm --no-dkms
```