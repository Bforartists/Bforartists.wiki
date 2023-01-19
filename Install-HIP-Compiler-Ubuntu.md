You only need three commands,

# Ubuntu 20.04
```
wget https://repo.radeon.com/amdgpu-install/22.10/ubuntu/focal/amdgpu-install_22.10.50100-1_all.deb
sudo apt-get install ./amdgpu-install_22.10.50100-1_all.deb
sudo amdgpu-install --usecase=rocm --no-dkms
```

# Ubuntu 22.04
```
wget https://repo.radeon.com/amdgpu-install/5.4/ubuntu/jammy/amdgpu-install_5.4.50400-1_all.deb
sudo apt-get install ./amdgpu-install_5.4.50400-1_all.deb
sudo amdgpu-install --usecase=rocm --no-dkms
```

# Rocky 8
```
sudo yum install https://repo.radeon.com/amdgpu-install/21.40.2/rhel/8.4/amdgpu-install-21.40.2.40502-1.el8.noarch.rpm
sudo amdgpu-install --usecase=rocm --no-dkms
```

note that --no-dkms option in the 3rd command skips installation of GPU drivers, GPU drivers should not be needed to compile,
also not installing GPU drivers is best when you are compiling in a docker container or a virtual machine, cloud or if you don't have an AMD GPU, or don't want to replace your drivers


More Details: https://rocmdocs.amd.com/en/latest/Installation_Guide/Installation_new.html