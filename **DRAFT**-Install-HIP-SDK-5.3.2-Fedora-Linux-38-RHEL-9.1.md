Based on: https://rocm.docs.amd.com/en/docs-5.3.2/deploy/linux/index.html

Install wget if not installed
```sh
sudo dnf install wget
```

Add the "EPEL" repository
```sh
wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
sudo rpm -ivh epel-release-latest-9.noarch.rpm
```

Enable the "CRB" repository
```sh
sudo crb enable
```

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
done
sudo yum clean all
```

Install the ROCm HIP SDK
```
sudo yum install rocm-hip-sdk
```