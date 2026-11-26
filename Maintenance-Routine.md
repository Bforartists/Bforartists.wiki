# Maintenance Routine

> 🔁 **What a maintainer does every week and at every release, in order. Each step links to its full guide.**

Two rhythms keep Bforartists alive: the **weekly** one (take in Blender, build, report, fix) and the **release** one (freeze, build every platform, publish). This page is the map; the linked pages have the details.

---

## 🗓️ Every week

Saturdays work best: the Blender Foundation is quiet, so `blender/main` holds still while you merge.

| # | When | What | Guide |
|---|---|---|---|
| 1 | 🌅 Saturday | 🔀 **Merge Blender** into a `merge-weekNN` branch with the merge script. Resolve conflicts with the Bforartists rules (BFA-marked hunks always survive). | [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists) |
| 2 | ☀️ Saturday | 🔨 **Build and test** the merge, push `merge-weekNN`, open the PR `Merge: Week NN`. | same page, step 2 |
| 3 | ☀️ Saturday | 📝 **Report**: generate the weekly report, open issues for new UI (icons, menus, toolshelf) with screenshots, and Manual tasks for user-facing changes. | [Weekly Reports & Documentation](https://github.com/Bforartists/Bforartists/wiki/Weekly-Reports) |
| 4 | 🌆 Saturday 18:00 | 🐧 **Linux devbuild**, automatic (WSL task). | [Building Linux Releases in WSL](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Releases-in-WSL) |
| 5 | 📅 During the week | 👀 **Review and merge** the merge PR, then the **fix round**: one branch and one PR per issue, art and design decisions collected for the maintainer. | [Git Workflow & Know-How](https://github.com/Bforartists/Bforartists/wiki/Git-Workflow) |
| 6 | 📅 During the week | ☁️ **Upload devbuilds** that weren't uploaded automatically. | [Uploading Builds to the Download Server](https://github.com/Bforartists/Bforartists/wiki/Uploading-Builds-to-the-Download-Server) |

> 🧪 **Being automated:** the merge chain (merge → resolve by rule → guard → build → PR text) is tested in [#6930](https://github.com/Bforartists/Bforartists/issues/6930); the Linux builds in [#7098](https://github.com/Bforartists/Bforartists/issues/7098).

---

## 🚀 Every release

The full tick-list is [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists). In short:

| # | Step | Guide |
|---|---|---|
| 1 | 🎨 **Prepare**: splash screen, version bump in `BKE_blender_version.h`, release branch `Bfa5v#.#.#` | [Releasing §0](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) |
| 2 | 🪟 **Windows**: ZIP + installer (+ MSIX) | [Building on Windows](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-Windows) |
| 3 | 🐧 **Linux**: one command makes the `.tar.xz`, `.deb` and `.AppImage`:<br>`… bforartists_wsl_builder.ps1 release -Distro BfaBuild -Branch Bfa5v#.#.#` | [Building Linux Releases in WSL](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Releases-in-WSL) |
| 4 | 🍎 **macOS**: build, sign, notarize, zip | [Building on macOS](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists-on-macOS) |
| 5 | 📰 **Release notes**: the tasks closed since the last release, as `Title #issue` | [Releasing §5](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) |
| 6 | 📚 **Documentation**: freeze the manual, PDF | [Preparing Documentation for a Release](https://github.com/Bforartists/Bforartists/wiki/How-to-prepare-documentation-for-a-release) |
| 7 | 🏷️ **GitHub release**: tag `v#.#.#` on `Bfa5v#.#.#`, attach every package | [Releasing §8](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) |
| 8 | ☁️ **Download server** + 🌐 **website** | [Uploading Builds](https://github.com/Bforartists/Bforartists/wiki/Uploading-Builds-to-the-Download-Server) · [Releasing §9](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists) |
| 9 | 📦 **Flatpak**: Flathub's bot opens a PR from the Linux `.tar.xz`; review, test, merge | [Updating the Flatpak](https://github.com/Bforartists/Bforartists/wiki/Updating-the-Flatpak) |

---

## 🧭 Who steps in where

Most steps run by script; a person is needed at a few gates:

- 🔴 **Conflicts that are design or usability calls** during the merge
- 🔨 **Build errors** the merge didn't obviously cause
- 👀 **Reviewing and merging PRs**: scripts and helpers open PRs, maintainers merge them
- 🏷️ **Cutting the release**: branch, tag, notes, publish

---

## 🔗 Related

- 🔀 [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists)
- 📝 [Weekly Reports & Documentation](https://github.com/Bforartists/Bforartists/wiki/Weekly-Reports)
- 🐧 [Building Linux Releases in WSL](https://github.com/Bforartists/Bforartists/wiki/Building-Linux-Releases-in-WSL)
- 🚀 [Releasing Bforartists](https://github.com/Bforartists/Bforartists/wiki/Releasing-Bforartists)
- 🧠 [Git Workflow & Know-How](https://github.com/Bforartists/Bforartists/wiki/Git-Workflow)
