Based on: https://rocm.docs.amd.com/en/docs-5.3.2/deploy/linux/index.html

Install kernel headers and development packages if not already installed
```
sudo dnf install kernel-headers kernel-devel
```

Add the AMDGPU repository to the system
```
cat << EOF | sudo tee -a /etc/yum.repos.d/amdgpu.repo
[amdgpu]
name=amdgpu
baseurl=https://repo.radeon.com/amdgpu/latest/rhel/9.1/main/x86_64
enabled=1
gpgcheck=1
gpgkey=https://repo.radeon.com/rocm/rocm.gpg.key
EOF
```

Add the ROCm Repository
```
cat << EOF | sudo tee -a /etc/yum.repos.d/rocm.repo
[rocm]
name=rocm
baseurl=https://repo.radeon.com/rocm/rhel9/rpm
enabled=1
priority=50
gpgcheck=1
gpgkey=https://repo.radeon.com/rocm/rocm.gpg.key
EOF
```

Clean cached files from enabled repositories
```
sudo dnf clean all
```

Install the ROCm HIP SDK
```
sudo dnf install rocm-hip-sdk
```