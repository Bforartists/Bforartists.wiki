1. Navigate to build folder (for example the "build_linux_release" folder)
2. Run the following commands

**If** on Rocky 8 run this:
```
sudo dnf install -y wget fuse
```
**if** on Ubuntu 22:
```
sudo apt install -y curl libfuse2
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

if everything went well the AppImage should be inside a directory named "out", you are free to rename the AppImage to indicate the release number