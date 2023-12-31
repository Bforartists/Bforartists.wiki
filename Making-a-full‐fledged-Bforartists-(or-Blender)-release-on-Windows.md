Some of the content here is from https://wiki.blender.org/w/index.php?title=Building_Blender/Windows&oldid=37691

=== Install Development Tools ===

Subversion, Git, CMake and Visual Studio '''must all be installed'''.

* Install [https://visualstudio.microsoft.com Visual Studio 2019 or 2022 Community Edition] (free, be sure to install the 'Desktop Development with C++' workload)
* Install a Subversion client, such as [https://tortoisesvn.net/downloads.html TortoiseSVN]
** In the installer, enable '''Command Line Client Tools'''.
* Install [https://gitforwindows.org/ Git for Windows]
** In the installer, choose to '''add Git to your PATH''' to ensure `make update` can correctly function.
* Install [https://cmake.org CMake]
** In the installer set the system path option to '''Add CMake to the system PATH for all users'''.

=== Starting the command prompt ===

Then open the command prompt window by hitting the Windows key+R, and then typing cmd.exe

''It is important that you use '''cmd.exe''' and not powershell or any other shell, the instructions below may not work otherwise.''

=== Download Sources and Libraries ===

Create a folder to store your copy of the Blender source code. This guide will assume your chosen folder is <code>C:\bfa_git</code>.

Download the Blender source code:
<source>
cd C:\bfa_git
git clone https://github.com/Bforartists/Bforartists.git
</source>

Download the Blender libraries:

<source>
cd C:\bfa_git\Bforartists
make update
</source>

make will automatically detect the libraries you need and offer to download them for you. Do note that this set of libraries is several gigabytes large and may take a while to download. 