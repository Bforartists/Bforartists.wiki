Based on: https://rocm.docs.amd.com/en/docs-5.3.2/deploy/linux/index.html

Install kernel headers and development packages if not already installed
```sh
sudo dnf install kernel-headers kernel-devel
```

Add the ROCm stack repository
```sh
ver=5.3.2
sudo tee --append /etc/yum.repos.d/rocm.repo <<EOF
[ROCm-$ver]
name=ROCm$ver
baseurl=https://repo.radeon.com/rocm/rhel9/$ver/main
enabled=1
priority=50
gpgcheck=1
gpgkey=https://repo.radeon.com/rocm/rocm.gpg.key
EOF
sudo yum clean all
```

Install the ROCm HIP SDK
```sh
sudo yum install rocm-hip-sdk
```

Make shared objects visible to linker
```sh
sudo tee --append /etc/ld.so.conf.d/rocm.conf <<EOF
/opt/rocm/lib
/opt/rocm/lib64
EOF
sudo ldconfig
```

Add binaries to user path permanently
```sh
echo "export PATH=\$PATH:/opt/rocm-5.3.2/bin" >> ~/.bash_profile
```