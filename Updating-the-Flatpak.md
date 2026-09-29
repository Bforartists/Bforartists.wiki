# Updating the Flatpak

> 📦 **Publish a new Bforartists release to Flathub.**

Bforartists is published on Flathub as `de.bforartists.Bforartists`. Flathub watches the GitHub releases, so once a release is out, updating the Flatpak is mostly review-and-merge.

---

## Steps

1. **Push a new Bforartists release** on GitHub (see [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists)).
2. **Wait a day** for Flathub to automatically pick it up.
3. Once Flathub opens a **PR**, **pull the branch locally**.
4. **Review the upstream Blender Flatpak** repo for manifest changes:
   👉 https://github.com/flathub/org.blender.Blender
   - Check the manifest **and the commit logs** (to understand *why* they changed something).
   - If a change makes sense, bring it into **`de.bforartists.Bforartists.yaml`**.
5. **Add release notes** to the newly-created release-notes tag in **`de.bforartists.Bforartists.metainfo.xml`**.
   - This file is **XML** — mind the syntax, and copy the format of previous entries.
6. **Push the changes** and wait for the **build-bot** to finish.
   - Install the build locally using the command the build-bot prints when done.
   - **Test that the program runs.**
7. **Merge the PR**, and wait about a day for Flathub to update. 🎉

---

## Screenshots

If you update screenshots, follow the Flathub quality guidelines:

👉 https://docs.flathub.org/docs/for-app-authors/metainfo-guidelines/quality-guidelines

Key points:

- 📸 Take screenshots on a **Linux desktop** — not Windows or macOS.
- 🖼️ The **first screenshot** should be **just the app window** — no extra graphics or full-desktop shots.
- ⚙️ Use **default settings**.
- 💬 **Add a caption to every screenshot.**
- ✨ Don't leave them blank — show off the app!

---

## Cautions

- ⚠️ Be careful when adjusting **sandboxing settings**.
- ⚠️ If you update the **Flatpak base** (runtime/SDK), **absolutely test it** before merging.

---

## Related

- 📦 [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists)
- 🐧 [Building Linux Packages](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Packages)
- 🍎 [Building Bforartists on macOS](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-macOS)
