Install kernel headers and development packages if not already installed
```
sudo dnf install kernel-headers kernel-devel
```

Add the AMDGPU repository to the system
```
cat > /etc/yum.repos.d/amdgpu.repo << EOL
[amdgpu]
name=amdgpu
baseurl=https://repo.radeon.com/amdgpu/latest/rhel/9.1/main/x86_64
enabled=1
gpgcheck=1
gpgkey=https://repo.radeon.com/rocm/rocm.gpg.key
EOL
```

Add the ROCm Repository
```
cat > /etc/yum.repos.d/rocm.repo << EOL
[rocm]
name=rocm
baseurl=https://repo.radeon.com/rocm/rhel9/rpm
enabled=1
priority=50
gpgcheck=1
gpgkey=https://repo.radeon.com/rocm/rocm.gpg.key
```

Clean cached files from enabled repositories, just in case
```
sudo dnf clean all
```

Install the ROCm HIP SDK
```
sudo dnf install rocm-hip-sdk
```