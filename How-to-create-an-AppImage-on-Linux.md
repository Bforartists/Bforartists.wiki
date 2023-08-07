1. Navigate to build folder (for example the "build_linux_release" folder)
2. Run the following commands

**If** on Rocky 8 (or 9) or Fedora run this:
```
sudo dnf install -y wget fuse
```
**if** on Ubuntu 22:
```
sudo apt install -y wget libfuse2
```

get a tar.gz of Bforartists release and cd into the directory containing it, then:

```
cp Bforartists-*-Linux.tar.gz Bforartists-Linux.tar.gz
wget https://iyadahmed.github.io/files/Bforartists.yml
wget --output-document=pkg2appimage.AppImage https://github.com/AppImageCommunity/pkg2appimage/releases/download/continuous/pkg2appimage-1807-x86_64.AppImage
chmod +x ./pkg2appimage.AppImage
./pkg2appimage.AppImage Bforartists.yml
```

if everything went well the AppImage should be inside a directory named "out", you are free to rename the AppImage to indicate the release number