> 📝 *Formerly titled `Setting up a full‐fledged Bforartists and Blender joint development environment on Windows for merging and release` (contained a non-ASCII hyphen) — renamed to a Windows-safe page title.*

If you are developing Bforartists, chances are, you also have Blender source code (for checking bug in Blender master, merging `addons`, `addons_contrib`, `locale` and `tools` folder, etc...), so this guide shows you how to setup a "joint" development environment to reduce storage and internet bandwidth usage

Some of the content here is from
<https://wiki.blender.org/w/index.php?title=Building_Blender/Windows&oldid=37691>

___

### Install Development Tools

Subversion, Git, CMake and Visual Studio **must all be installed**.

- Install [Visual Studio 2019 or 2022 Community
  Edition](https://visualstudio.microsoft.com) (free, be sure to install
  the 'Desktop Development with C++' workload)
- Install a Subversion client, such as
  [TortoiseSVN](https://tortoisesvn.net/downloads.html)
  - In the installer, enable **Command Line Client Tools**.
- Install [Git for Windows](https://gitforwindows.org/)
  - In the installer, choose to **add Git to your PATH** to ensure
    \`make update\` can correctly function.
- Install [CMake](https://cmake.org)
  - In the installer set the system path option to **Add CMake to the
    system PATH for all users**.

___

### Starting the command prompt

Then open the command prompt window by hitting the Windows key+R, and
then typing cmd.exe

*It is important that you use **cmd.exe** and not powershell or any
other shell, the instructions below may not work otherwise.*

___

### Download Sources and Libraries

Create a folder to store your copy of the Bforartists and Blender source code. This
guide will assume your chosen folder is `C:\bfa_blender_git`.

Download the Bforartists source code:
```cmd
cd C:\bfa_git_blender
mkdir bfa_git
cd bfa_git
git clone https://github.com/Bforartists/Bforartists.git
```

Download the Blender source code:
```cmd
cd C:\bfa_git_blender
mkdir blender_git
cd blender_git
git clone https://projects.blender.org/blender/blender.git
```

Download the pre-compiled libraries:
```cmd
cd C:\bfa_git_blender\blender_git\blender
make update
```

the `make` command will automatically detect the libraries you need and offer to
download them for you. Do note that this set of libraries is several
gigabytes large and may take a while to download.

___

### Syncing pre-compiled libraries between `blender_git` and `bfa_git` folders

Open **cmd.exe** as **Administrator**
execute the following command
```cmd
mklink /D C:\bfa_blender_git\bfa_git\lib C:\bfa_blender_git\blender_git\lib
```
you can also use a graphical tool called LinkShellExtension, install it from [here](https://schinagl.priv.at/nt/hardlinkshellext/HardLinkShellExt_X64.exe) then follow [instructions](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html#usinglinkshellextension), **make sure to choose the "Symbolic Link" option from the "Drop As" menu that is show in the instructions**, other options might work but I have not tested them.

___

### Compile and test

With the libraries linked, run the `make` targets from a **`cmd.exe`** (not PowerShell) at the repository root:

```cmd
make lite      REM fastest - disables most dependencies, mostly the GUI
make debug     REM feature-complete and quick enough for testing
make release   REM slow, GPU-heavy - full release build
```

If the build completes, the application launches from the `bin/` folder. 🎉

Optional GPU acceleration (CUDA, HIP or OptiX) is covered in [Dependencies & GPU Setup](https://github.com/Bforartists/Bforartists/wiki/Dependencies-and-GPU-Setup).

If the build fails, see [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) — dirty submodules and stale build folders are the most common causes.