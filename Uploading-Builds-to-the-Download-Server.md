# Uploading Builds to the Download Server

> 🗂️ **🚧 Work in Progress** — [#6924](https://github.com/Bforartists/Bforartists/issues/6924).

> 📦 **How to put Bforartists builds on `downloads.bforartists.com`, check them, and fix failed uploads.**

Builds live in the R2 bucket **`bforartists-downloads`**, in one flat folder, with their original file names. Every file is downloadable at:

```
https://downloads.bforartists.com/<file name>
```

Example: `https://downloads.bforartists.com/Bforartists-5.2.0-Windows.zip`

> 🔒 **Maintainers only.** Downloading is open to everyone, but uploading needs your own R2 token (ask a maintainer for one).

Before you start: do the one-time **rclone setup** in [Server 2.0 Overview](https://github.com/Bforartists/Bforartists/wiki/Server-2.0-Overview#-access--credentials).

---

## 🚀 Release day: upload new builds

1. Put the release files in one local folder, e.g. `Z:\Bforartists_binaries\downloads\`.
2. Upload (only new or changed files are sent):

```powershell
rclone copy "Z:\Bforartists_binaries\downloads" r2:bforartists-downloads --progress --transfers 4 --s3-chunk-size 64M --retries 10 --low-level-retries 20
```

3. Check the files arrived:

```powershell
rclone check "Z:\Bforartists_binaries\downloads" r2:bforartists-downloads --size-only --one-way
```

`0 differences found` = done ✅

4. Open one link in a browser to test, then put the links on the website's download page.

> ⚠️ Always use **`rclone copy`**, never `rclone sync`, for builds. `sync` makes the bucket an exact mirror of your folder and **deletes** any build that isn't on your disk.

### Upload a single file

```powershell
rclone copy "Z:\Bforartists_binaries\downloads\Bforartists-5.3.0-Windows.zip" r2:bforartists-downloads --progress
```

### Replace a file with the same name

Upload it the same way, then **purge the cache** for that URL (see [Server 2.0 Overview → Cache](https://github.com/Bforartists/Bforartists/wiki/Server-2.0-Overview#-cache)). Better: give fixed builds a new name (`-hotfix1`).

---

## 🔍 Browse what's online

```powershell
rclone ls r2:bforartists-downloads                     # everything, with sizes
rclone ls r2:bforartists-downloads --include "*5.3*"   # just 5.3
rclone size r2:bforartists-downloads                   # total count and size
```

Or in the Cloudflare dashboard: **R2 → bforartists-downloads → Objects**.

### Delete a build

```powershell
rclone deletefile r2:bforartists-downloads/Bforartists-OLD-NAME.zip
```

Deleting is permanent. There is no trash.

---

## 🧯 Troubleshooting

| Error | Meaning | Fix |
|---|---|---|
| `dial tcp: lookup ...r2.cloudflarestorage.com: no such host` | Your PC briefly lost its internet / DNS. Those files were skipped. | Run the same `rclone copy` again when the first run ends. It only uploads what's missing. |
| `AccessDenied` on `rclone lsd r2:` | Your token is scoped to specific buckets. | Normal. Use `rclone ls r2:bforartists-downloads`. |
| `AccessDenied` on a bucket | Token doesn't include this bucket, or was deleted. | Ask a maintainer for a new token that includes this bucket, then re-run `rclone config create ...`. |
| `rclone` not recognized | PATH not reloaded after install. | Reopen PowerShell, or run the `$env:Path = ...` line from the Overview. |
| Upload stopped halfway | Network drop or PC sleep. | Run the same command again. Half-finished uploads are cleaned up by R2 automatically after 7 days. |

---

## 🗄️ Old download links

Older builds were served from `bforartists.de/data/binaries/<file name>`. The file names were kept identical, so old links can be redirected to `https://downloads.bforartists.com/<same name>`.
