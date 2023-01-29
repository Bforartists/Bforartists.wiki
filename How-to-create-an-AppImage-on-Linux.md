1. Navigate to build folder (for example the "build_linux_release" folder)
2. Run the following commands

**If** on Rocky 8 run this before the rest of commands, if on Ubuntu or other skip this:
```
sudo dnf install -y wget fuse
```
Rest of commands
```
cpack -G TGZ
mv Bforartists-*-Linux.tar.gz Bforartists-Linux.tar.gz
wget https://gist.githubusercontent.com/iyadahmed/f7a0c2075dac721a61027308d1b776dd/raw/abb11116a2b9d53913094c7839515bb44a6f3f95/Bforartists.yml
curl -o pkg2appimage.AppImage -L https://github.com/AppImageCommunity/pkg2appimage/releases/download/continuous/pkg2appimage-1807-x86_64.AppImage
chmod +x ./pkg2appimage.AppImage
./pkg2appimage.AppImage Bforartists.yml
```
At Ubuntu you might need to install curl and fuse while the process. The curl version number may change in the future.
```
sudo apt install curl # version 7.81.0-1ubuntu1.7
sudo apt install fuse
```

if everything went well the AppImage should be inside a directory named "out", you are free to rename the AppImage to indicate the release number