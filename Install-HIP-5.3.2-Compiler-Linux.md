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

## Rocky 8
```
sudo yum install kernel-headers-`uname -r` kernel-devel-`uname -r`
sudo yum install epel-release
sudo nano /etc/yum.repos.d/rocm.repo
```
* paste this text into the file
```
[rocm]
name=rocm
baseurl=https://repo.radeon.com/rocm/rhel8/5.3.2/main/
enabled=1
gpgcheck=1
gpgkey=https://repo.radeon.com/rocm/rocm.gpg.key
```
* save and exit the file using Ctrl+S followed by Ctrl+X
```
sudo yum clean all
sudo yum -y --enablerepo=powertools install rocm-hip-sdk
```
lock version for all installed rocm packages so that dnf and yum won't complain when updating
```
sudo dnf install python3-dnf-plugin-versionlock
sudo dnf versionlock add rocm*
```

More Details: https://docs.amd.com/bundle/ROCm-Installation-Guide-v5.3.2/page/How_to_Install_ROCm.html