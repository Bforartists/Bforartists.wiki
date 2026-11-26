# Releasing Bforartists

> 🚀 **The release checklist — from version bump to the website announcement.**

This is the master checklist for cutting an official Bforartists release. Packaging-specific steps live on their own pages (Windows, Linux, macOS, Flatpak); this page ties them together and covers the shared preparation.

> 💡 Read it top to bottom the first time. Later, use it as a tick-list.

---

## 0. Preliminary

1. **Change the splash screen** — use GIMP or Inkscape, and **update the version number** in the image.
2. **Bump the Bforartists version in the source:**
   ```
   source/blender/blenkernel/BKE_blender_version.h   →   BFORARTISTS_VERSION
   ```
   Use the point form, e.g. `3.2.1`.
3. **Build a clean "Release" build from scratch**, with the GPU backends enabled:
   - [x] OptiX path set (`OPTIX_ROOT_DIR`)
   - [x] Cycles CUDA binaries enabled
   - [x] HIP enabled (and HIP-RT)
   - [x] oneAPI enabled
4. **Test the build** — double-check nothing is broken:
   - Version shown in the **splash screen**
   - Version shown in the **footer / status bar**
5. **Create a branch** for the release:
   ```
   Bfa5v#.#.#
   ```

---

## 1. Windows

Full guide: [Building Bforartists on Windows](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-Windows).

1. Pack the Windows build into a ZIP:
   ```
   Bforartists-#.#.#-Windows.zip
   ```
   Add the release-notes file.
2. Prepare the installer with **Inno Setup Studio** (`innosetupinstallbfa.iss`):
   - Change the version.
   - Change the absolute paths to the release files and the output folder.
   - Generate a **new App ID** (Tools → Generate new GUID).
3. **Compile the installer** and **test it**.
4. (Optional) Take a "beauty" screenshot for the release page.
5. For the **Windows Store**, build the `.msix` — see [MSIX for the Windows Store](https://github.com/Bforartists/Bforartists/wiki/How-to-create-a-.msix-file-for-the-Windows-Store).

---

## 2. Linux

Full guide: [Building Linux Packages](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Packages) (`.deb`, `.tar.xz`, `.AppImage`).

> 💡 **On a Windows PC:** one command builds the release branch in Rocky Linux 8 (WSL) and makes all three packages: `bforartists_wsl_builder.ps1 release -Distro BfaBuild -Branch Bfa5v#.#.#`. See [Building Linux Releases in WSL](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Releases-in-WSL).

1. Build the Linux release with CUDA / OptiX / HIP enabled.
2. Produce the `.deb`, `.tar.xz` and `.AppImage`.
3. Test each one before uploading.

---

## 3. macOS

Full guide: [Building Bforartists on macOS](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-macOS).

1. Build the Intel (and/or universal) release.
2. Sign and notarize the app bundle for a clean Gatekeeper experience.
3. Zip the `Bforartists.app`.

---

## 4. Flatpak

Full guide: [Updating the Flatpak](https://github.com/Bforartists/Bforartists/wiki/Updating-the-Flatpak).

Flathub updates itself after the GitHub release — you review the PR, sync the manifest with upstream Blender's, add release notes, and merge.

---

## 5. Release notes

1. **Load the logs** from TortoiseGit for the period since the last release.
2. Set the date range from the last release, and filter to the developers who committed to Bforartists.
3. **Copy the task subjects** to the clipboard and paste them into the release-notes file in the release repository:
   ```
   releasenotes_bforartistsX_XXX.txt
   ```
4. Repeat for each developer.
5. **Clean up** in VS Code:
   - Remove empty lines: Find `^$\n` (regex), Replace with nothing.
   - Remove the merge-request lines.
6. **Add the header** — a line, the version, and the date:
   ```
   -------------------------------------------------------
   Release Notes - Bforartists 5 Version #.#.# - DD.MM.YYYY
   ```
7. **Add the header description** — keep it short but punchy, and include the two links:
   ```
   You can report bugs in the GitHub tracker:
   https://github.com/Bforartists/Bforartists/issues

   Official Webpage:
   https://www.bforartists.de
   ```
   Then a short summary of the release (e.g. "a maintenance release, with the changes from Blender #.#.#, plus …").

> 💡 See also [Weekly Reports & Documentation](https://github.com/Bforartists/Bforartists/wiki/Weekly-Reports) for gathering the change list.

---

## 6. Repositories & files

- Create the **release repository** on Nextcloud (it syncs to everyone):
  ```
  Bforartists X.X.X/
    ├── convert/
    ├── bfainstaller/
    ├── Innosetupinstallbfa.iss
    ├── releasenotes_bforartistsX_XXX.txt
    └── werbetex.txt
  ```

---

## 7. Documentation

Full guide: [Preparing Documentation for a Release](https://github.com/Bforartists/Bforartists/wiki/How-to-prepare-documentation-for-a-release) — freeze the manual, compile the PDF, and publish it.

---

## 8. GitHub release

1. Commit the release-notes changes to `master`.
2. Create/push the release branch: `Bfa5v#.#.#`.
3. On GitHub, open **Draft a new release**:
   - Tag: `v#.#.#`
   - Target: the release branch you just made
4. **Title:**
   ```
   Bforartists 5 Version #.#.#
   ```
5. **Body** (adapt the release notes):
   ```
   Hello Friends!

   <SUMMARY FROM RELEASE NOTES>

   <EXTRA INFO FROM RELEASE NOTES>

   Splashscreen is kindly provided by **<artist>**

   The binary downloads are attached. Yet per usual they can also be found in the
   download section of the official website:
   https://www.bforartists.de/download/

   The release notes can be found here:
   https://www.bforartists.de/release-notes/

   Thank you!

   - Draise and the rest of the Team
   ```
6. **Upload the binaries**: Windows installer + ZIP, Linux `.deb` / `.tar.xz` / `.AppImage`, macOS zip.
7. Enable **Discussions** for the release and set it to the **Releases** tag.

---

## 9. Website

- On WordPress (Elementor), create a new entry and paste the release notes below the line. Add the date.
- **File links** live under:
  ```
  https://www.bforartists.de/data/binaries/
  ```
  | Platform | File |
  |----------|------|
  | 🪟 Windows | `Install_BforartistsX_XXX.exe` |
  | 🪟 Windows | `Bforartists-X.X.X-Windows.zip` |
  | 🐧 Linux | `Bforartists-X.X.X-Linux.tar.xz` |
  | 🐧 Linux | `Bforartists-X.X.X-x86_64.AppImage` |
- Let **Reiner** know, and update the download links and copy on the site.

---

## Related

- 🪟 [Building Bforartists on Windows](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-Windows) & [MSIX](https://github.com/Bforartists/Bforartists/wiki/How-to-create-a-.msix-file-for-the-Windows-Store)
- 🐧 [Building Linux Packages](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Packages)
- 🍎 [Building Bforartists on macOS](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-macOS)
- 📦 [Updating the Flatpak](https://github.com/Bforartists/Bforartists/wiki/Updating-the-Flatpak)
- 📚 [Preparing Documentation for a Release](https://github.com/Bforartists/Bforartists/wiki/How-to-prepare-documentation-for-a-release)
- 📝 [Weekly Reports & Documentation](https://github.com/Bforartists/Bforartists/wiki/Weekly-Reports)
