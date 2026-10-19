# Online Essentials Asset Library

> 🗂️ **🚧 Planned — [#6728](https://github.com/Bforartists/Bforartists/issues/6728).**

> 🎨 **Bforartists' Online Essentials = Blender's Online Essentials + our own thumbnails and categories, served from `assets.bforartists.com`.**

Artists see them in the **Asset Browser → Essentials** (with *Online Access* and *Online Essentials* on in Preferences). Tracking issue: [#6728](https://github.com/Bforartists/Bforartists/issues/6728).

---

## 🧭 How it works

```
Blender's assets            our changes                        online
(blender-assets repo)  +  assets_bfa/online_essentials/  ──▶  assets.bforartists.com/essentials/
```

- We **never edit Blender's `.blend` files**, so Blender's new assets keep arriving with every update.
- Our changes live in the Bforartists repo, in **`assets_bfa/online_essentials/`**.
- One script combines both and uploads: **`tools/utils/bforartists_online_essentials.py`**.

---

## 🛠️ One-time setup

1. Clone Blender's assets **next to** your Bforartists folder:
   ```
   git clone https://projects.blender.org/blender/blender-assets.git
   ```
   (e.g. `C:\3D_Stuff\Bforartists_sync` and `C:\3D_Stuff\blender-assets`)
2. Set up **rclone** with your R2 token: see [Server 2.0 Overview](https://github.com/Bforartists/Bforartists/wiki/Server-2.0-Overview#-access--credentials).

---

## 🔄 Update from Blender

From the Bforartists folder:

```
python tools/utils/bforartists_online_essentials.py update
```

It pulls Blender's latest assets, applies our changes, shows what will change online, and **asks before uploading**.

Or let the weekly merge do it: add `--sync-essentials` to the [merge script](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists).

---

## 🖼️ Change a thumbnail

1. Find where the thumbnail goes:
   ```
   python tools/utils/bforartists_online_essentials.py find "clay strips"
   ```
2. Save your image as **`.webp`** at the path it prints (inside `assets_bfa/online_essentials/thumbnails/`).
3. Check it: `... build`, then add `bfa_online_essentials_build` (next to your Bforartists folder) as a local asset library in Preferences.
4. Happy? Commit it in a PR, then run `update` to publish.

---

## 🗂️ Change categories

| I want to… | Do this in `assets_bfa/online_essentials/` |
|---|---|
| Rename or reorder categories | Copy Blender's `blender_assets.cats.txt` here and edit the paths (keep the IDs) |
| Move one asset to another category | Add `"Asset name": "Category/Path"` to `catalog_map.json` |
| Change the library name | Edit `library.json` |

Then `build` to check, PR, `update` to publish.

---

## 🧯 If something goes wrong

| Message | Fix |
|---|---|
| *Thumbnail not used, no asset has this path* | Typo in the path: run `find` again |
| *is not a .webp image* | Export as WebP |
| *.blend files are Git LFS pointers* | In `blender-assets`: `git lfs pull` |
| *No published library at …* | Clone `blender-assets` next to Bforartists, or pass `--assets-repo <path>` |

Uploading the wrong thing? Run `update` again from a good state: the online copy always matches the last build.
