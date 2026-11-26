# Building Linux Releases in WSL

> 🐧 **Build the official Linux packages on a Windows PC, the same way Blender builds its own: in Rocky Linux 8.**

> 🧪 **Experimental** ([#7098](https://github.com/Bforartists/Bforartists/issues/7098)). The scripts live on the `7098-…` branch until that work is merged into `master`.

One Windows PC can make the Linux builds too: a **Rocky Linux 8** system runs inside Windows through **WSL**, with Blender's own build toolchain. The result runs on old and new Linux distros and includes the Cycles GPU kernels.

| You get | From |
|---|---|
| 🧪 A weekly **devbuild** `linux-devbuild-DD-MM-YYYY.tar.xz` | `run` (or the Saturday task) |
| 📦 The **release** `.tar.xz`, `.deb` and `.AppImage` | `release -Branch Bfa5v#.#.#` |
| 🫙 The **Flatpak** | Flathub repackages the release `.tar.xz` (see [Updating the Flatpak](https://github.com/Bforartists/Bforartists/wiki/Updating-the-Flatpak)) |

---

## 🧭 How it works

```
🪟 Windows ──▶ 🐧 WSL: Rocky Linux 8 "BfaBuild" ──▶ 🔨 make ──▶ 📦 packages ──▶ 🌍 GitHub / devbuilds / Flathub
```

| Piece | What it is |
|---|---|
| 🐧 **WSL** | Windows Subsystem for Linux: a real Linux running inside Windows. Each Linux install is a *distro*. |
| 🪨 **Rocky Linux 8** | An old, very stable Linux. Programs built on an older Linux run on newer ones (not the other way round), which is why Blender's official builds use it. |
| 💽 **`BfaBuild`** | The build distro. Its whole disk is one file, e.g. `Z:\WSL\BfaBuild\ext4.vhdx`, so it can live on any drive. |
| 🧰 **Toolchain** | Installed by Blender's `build_files/build_environment/linux/linux_rocky8_setup.sh`: **gcc 14** (compiler), **CUDA 12.8** (NVIDIA kernels), **ROCm/HIP 7.2.1** (AMD kernels). |
| 📦 **Packaging** | `tools/utils/bforartists_package_linux.sh` (see [Building Linux Packages](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Packages)). |

### 🎮 The two scripts

| Script | Runs on | Role |
|---|---|---|
| `tools/utils/bforartists_wsl_builder.ps1` | 🪟 Windows (PowerShell) | **The remote control**: `setup`, `image`, `test`, `run`, `release`, `open`, `schedule`, `status` |
| `tools/utils/bforartists_linux_builder.sh` | 🐧 Inside BfaBuild | **The worker**: updates the source, builds, test-starts, packages, uploads. One log per run. |

Inside BfaBuild everything sits in `~/bfa` (`/root/bfa`):

```
~/bfa/Bforartists               the source: its own clone, separate from your Windows checkout
~/bfa/bfa_build_linux_release   the release build      (~/bfa/bfa_build_linux_lite: the quick test build)
~/bfa/build_output              tar/  deb/  appimage/
~/bfa/logs                      one log per run
~/bfa/optix                     optional: NVIDIA OptiX SDK (see below)
```

From Windows, open them in File Explorer at `\\wsl$\BfaBuild\root\bfa`.

---

## ▶️ First-time setup

You need **WSL** (`wsl --update`), a PC with **32 GB RAM or more**, and **~120 GB free** on the drive you pick (here `Z:`). Run everything in **PowerShell as your normal user**.

### 1. Download Rocky Linux 8 and create `BfaBuild`

```powershell
New-Item -ItemType Directory -Force Z:\WSL\BfaBuild, Z:\WSL\tools | Out-Null
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest https://dl.rockylinux.org/pub/rocky/8/images/x86_64/Rocky-8-Container-Base.latest.x86_64.tar.xz -OutFile Z:\WSL\rocky8.tar.xz
wsl --import BfaBuild Z:\WSL\BfaBuild Z:\WSL\rocky8.tar.xz --version 2
wsl -d BfaBuild -- cat /etc/rocky-release
```

✅ Prints `Rocky Linux release 8.10 …`. BfaBuild runs as root: it's only used for builds.

> 💡 If `--import` refuses the `.tar.xz`, unpack it with Python first and import `Z:\WSL\rocky8.tar`:
> ```powershell
> python -c "import lzma, shutil; shutil.copyfileobj(lzma.open(r'Z:\WSL\rocky8.tar.xz'), open(r'Z:\WSL\rocky8.tar', 'wb'))"
> ```

### 2. Get the two scripts

```powershell
$b = 'https://raw.githubusercontent.com/Bforartists/Bforartists/7098-development---tools---linux---weekly-linux-devbuilds-from-wsl-in-the-rocky-8-build-environment/tools/utils'
Invoke-WebRequest "$b/bforartists_wsl_builder.ps1" -OutFile Z:\WSL\tools\bforartists_wsl_builder.ps1
Invoke-WebRequest "$b/bforartists_linux_builder.sh" -OutFile Z:\WSL\tools\bforartists_linux_builder.sh
```

> 🔄 To update the scripts later, download them again. The PowerShell script copies the new worker into BfaBuild on its next run.

### 3. Setup, toolchain, test build

| Step | Command | Time | Ends with |
|---|---|---|---|
| 🧠 **Setup**: WSL memory (75% of RAM) + 32 GB swap on Z:, basic tools, clone the source | `… setup -Distro BfaBuild -SwapFile Z:\WSL\swap.vhdx` | 30–60 min | `Setup done` |
| 🧰 **Toolchain**: gcc 14, CUDA, ROCm (~25 GB) | `… image -Distro BfaBuild` | 30–60 min | `Rocky 8 toolchain installed` |
| 🧪 **Test**: `make update` + quick `make lite` + start it once | `… test -Distro BfaBuild` | 1–2 h | `Test build works` |

`…` = `powershell -ExecutionPolicy Bypass -File Z:\WSL\tools\bforartists_wsl_builder.ps1`

> ⚠️ `setup` restarts WSL once so the memory settings apply. Open WSL windows close.

---

## 🔁 Everyday commands

| I want to… | Command (`…` as above) |
|---|---|
| 🧪 Make a devbuild now | `… run -Distro BfaBuild` |
| ⏰ Make a devbuild every Saturday at 18:00 | `… schedule -Distro BfaBuild -Day Saturday -Time 18:00` |
| 📦 Make the release packages | `… release -Distro BfaBuild -Branch Bfa5v#.#.#` |
| 🔍 Build any branch or tag | add `-Branch <name>` to `test`, `run` or `release` |
| 🖥️ Open the newest build on the Windows desktop | `… open -Distro BfaBuild` |
| 📋 See what's there | `… status -Distro BfaBuild` |

**What each run does:** pull the branch (default `master`) → `make update` → `make release` (or `make lite` for `test`) → start the build once without a window to check it runs → package → upload (devbuilds only, when set up).

### 📦 Release builds

```powershell
powershell -ExecutionPolicy Bypass -File Z:\WSL\tools\bforartists_wsl_builder.ps1 release -Distro BfaBuild -Branch Bfa5v5.3.0
```

Builds the release branch exactly, then makes all three packages in `\\wsl$\BfaBuild\root\bfa\build_output`:

| Package | Folder |
|---|---|
| `Bforartists-X.Y.Z-Linux.tar.xz` (also Flathub's input) | `tar\` |
| `bforartists_X.Y.Z.deb` | `deb\` |
| `Bforartists-X.Y.Z-x86_64.AppImage` | `appimage\` |

Attach them to the GitHub release. Flathub's bot then opens its update PR from the `.tar.xz` ([Updating the Flatpak](https://github.com/Bforartists/Bforartists/wiki/Updating-the-Flatpak)). The first release run installs `dpkg` and downloads `appimagetool` by itself.

### 🟦 OptiX

[Releases](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) include OptiX (NVIDIA ray tracing). Its SDK is a login-only NVIDIA download, so it isn't installed automatically:

1. Download the Linux OptiX SDK (see [Installing the OptiX SDK](https://github.com/Bforartists/Bforartists/wiki/Installing-OptiX-SDK)).
2. Unpack it so that `~/bfa/optix/include/optix.h` exists (`\\wsl$\BfaBuild\root\bfa\optix`).

The builder then uses it on every build. Without it, a release build warns and has CUDA and HIP but no OptiX.

### ☁️ Uploading devbuilds (optional)

Uploads go to the `bforartists-devbuilds` R2 bucket with **rclone** ([Uploading Builds to the Download Server](https://github.com/Bforartists/Bforartists/wiki/Uploading-Builds-to-the-Download-Server)). Rocky 8 doesn't package rclone, so install it once from rclone's site, then `rclone config` with a key limited to that bucket (never in Git or chat). Add `-DevbuildsRemote "<remote>:bforartists-devbuilds"` to `run` and `schedule`. Uploads use `rclone copy`, never `sync`, so nothing on the server is deleted.

---

## 🆘 Troubleshooting

| Problem | Fix |
|---|---|
| `Failed to attach disk '…rancher-desktop…\ext4.vhdx'` | `wsl --` without `-d` uses your **default** distro, here a broken Rancher Desktop one. Always pass `-d BfaBuild` / `-Distro BfaBuild`. |
| `A distribution with the supplied name already exists` | The first import worked. Check with `wsl -d BfaBuild -- cat /etc/rocky-release`. To start over: `wsl --unregister BfaBuild`. |
| `No match for argument: rclone` | Harmless: Rocky 8 has no rclone package. Only needed for uploads (see above). |
| `Unable to find 'libwayland-cursor.so'` when opening a build | Window libraries missing. `image` installs them now; on an older setup run `wsl -d BfaBuild -- dnf -y install libwayland-client libwayland-cursor libwayland-egl libxkbcommon libX11 libXi libXxf86vm libXcursor libXrandr libXinerama libXfixes mesa-libGL mesa-libEGL mesa-dri-drivers` |
| `EGL_BAD_MATCH` / `The Wayland connection broke` | WSL's GPU driver for Linux (Mesa d3d12) isn't in Rocky 8. `open` draws in software over X11 instead (slow viewport, fine for a check). Test GPU features on a real Linux machine. |
| Tiny window / tiny interface | `open` starts maximized. WSL ignores Windows display scaling: set **Preferences › Interface › Resolution Scale** to 1.5–2 once. |
| A step stops with a red ✘ | Read the newest log in `\\wsl$\BfaBuild\root\bfa\logs`. Re-running the same command is safe. |
| Disk full | The build needs 80–100 GB inside BfaBuild. Keep BfaBuild on a big drive. |

---

## 🔗 Related

- 🔧 [Maintenance Routine](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Routine)
- 🐧 [Building Linux Packages](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Packages)
- 🚀 [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists)
- 📦 [Updating the Flatpak](https://github.com/Bforartists/Bforartists/wiki/Updating-the-Flatpak)
- 🗄️ [Building on Rocky8 Linux (legacy, by hand)](https://github.com/Bforartists/Bforartists/wiki/Building-a-Bforartists-(or-Blender)-3.5-release-build-on-Rocky8-Linux)
