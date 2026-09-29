> 🗄️ *Archived. Formerly titled `*ARCHIVED*: Installing CUDA 11.1 Toolkit only (no driver, no Nvidia GPU needed) Ubuntu 20.04`.*

Sum up, see below for details
```
sudo apt install -y software-properties-common wget
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin
sudo mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600
sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/3bf863cc.pub
sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/ /"
sudo apt-get update
sudo apt-get -y install cuda-toolkit-11-1
```


1. Install "add-apt-repository" tool:  
`sudo apt install software-properties-common`
2. Download CUDA Ubuntu 20.04 repo pin file:  
`wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin`  
if you don't have wget, install it `sudo apt install wget`
3. Move the pin file to apt preferences folder  
`sudo mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600`
4. Install new Nvidia signing key:  
`sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/3bf863cc.pub`  
info: https://developer.nvidia.com/blog/updating-the-cuda-linux-gpg-repository-key/
5. Add CUDA Ubuntu 20.04 repo  
`sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/ /"`
6. Update packages list `sudo apt-get update`
7. Install CUDA Toolkit only `sudo apt-get -y install cuda-toolkit-11-1`