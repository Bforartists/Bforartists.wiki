# Official instructions from AMD:
(to avoid installing the gpu driver, skip installing the `amdgpu-dkms` package if using package manger, or skip the "graphics" usecase when using the amdgpu script.)
https://rocm.docs.amd.com/projects/install-on-linux/en/latest/tutorial/quick-start.html

# Our old instructions (for archival purposes):

NOTE: if you want to automate these commands you might need to adjust them (for example adding -y to automatically accept prompts)

# Ubuntu
Based on: https://rocm.docs.amd.com/en/docs-5.3.2/deploy/linux/installer/install.html
## Ubuntu 20.04
```
sudo apt-get update
wget https://repo.radeon.com/amdgpu-install/5.3.2/ubuntu/focal/amdgpu-install_5.3.50302-1_all.deb
sudo apt-get install ./amdgpu-install_5.3.50302-1_all.deb
sudo amdgpu-install --usecase=rocm --no-dkms
```

## Ubuntu 22.04
```
sudo apt-get update
wget https://repo.radeon.com/amdgpu-install/5.3.2/ubuntu/jammy/amdgpu-install_5.3.50302-1_all.deb
sudo apt-get install ./amdgpu-install_5.3.50302-1_all.deb
sudo amdgpu-install --usecase=rocm --no-dkms
```

note that --no-dkms option in the 3rd command skips installation of GPU drivers, GPU drivers should not be needed to compile,
also not installing GPU drivers is best when you are compiling in a docker container or a virtual machine, cloud or if you don't have an AMD GPU, or don't want to replace your drivers

# Rocky 8
based on: https://rocm.docs.amd.com/en/docs-5.3.2/deploy/linux/index.html

Install wget if not already installed
```bash
sudo dnf install wget
```

Add the "EPEL" repository
```bash
wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
sudo rpm -ivh epel-release-latest-8.noarch.rpm
```

Install the dnf config-manager plugin, needed for the next step
```bash
sudo dnf install 'dnf-command(config-manager)'
```

Enable the "CRB" repository
```bash
sudo crb enable
```

Add the ROCm stack repository
```bash
ver=5.3.2
sudo tee --append /etc/yum.repos.d/rocm.repo <<EOF
[ROCm-$ver]
name=ROCm$ver
baseurl=https://repo.radeon.com/rocm/rhel8/$ver/main
enabled=1
priority=50
gpgcheck=1
gpgkey=https://repo.radeon.com/rocm/rocm.gpg.key
EOF
sudo yum clean all
```

Install the ROCm HIP SDK
```bash
sudo yum install rocm-hip-sdk
```

Make shared objects visible to linker
```bash
sudo tee --append /etc/ld.so.conf.d/rocm.conf <<EOF
/opt/rocm/lib
/opt/rocm/lib64
EOF
sudo ldconfig
```

Add binaries to user path permanently
```bash
echo "export PATH=\$PATH:/opt/rocm-5.3.2/bin" >> ~/.bash_profile
```