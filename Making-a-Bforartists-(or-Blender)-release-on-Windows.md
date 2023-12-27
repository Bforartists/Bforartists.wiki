Some of the content here is from https://wiki.blender.org/w/index.php?title=Building_Blender/Windows&oldid=37691

### Install Development Tools

Subversion, Git, CMake and Visual Studio '''must all be installed'''.

* Install [https://visualstudio.microsoft.com Visual Studio 2019 or 2022 Community Edition] (free, be sure to install the 'Desktop Development with C++' workload)
* Install a Subversion client, such as [https://tortoisesvn.net/downloads.html TortoiseSVN]
** In the installer, enable '''Command Line Client Tools'''.
* Install [https://gitforwindows.org/ Git for Windows]
** In the installer, choose to '''add Git to your PATH''' to ensure `make update` can correctly function.
* Install [https://cmake.org CMake]
** In the installer set the system path option to '''Add CMake to the system PATH for all users'''.
