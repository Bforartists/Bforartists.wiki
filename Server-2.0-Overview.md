# Server 2.0 Overview

> 🗂️ **🚧 Work in Progress** — [#6924](https://github.com/Bforartists/Bforartists/issues/6924).

> ☁️ **Where Bforartists' files live, who can change them, and which page to read for each job.**

Server 2.0 replaces the old `bforartists.de` file server. All **static files** (builds, the Online Essentials asset library, Git LFS objects) live in **Cloudflare R2** object storage. R2 has **no download (egress) fees** and grows without resizing disks. The **Contabo VPS** is only for things that need a running server (Nextcloud, a future marketplace).

---

## 🗺️ Map

| Service | Address | R2 bucket | Public? | How to update |
|---|---|---|---|---|
| 📦 Builds / downloads | `https://downloads.bforartists.com/<file>` | `bforartists-downloads` | ✅ read | [Uploading Builds](https://github.com/Bforartists/Bforartists/wiki/Uploading-Builds-to-the-Download-Server) |
| 🎨 Online Essentials | `https://assets.bforartists.com/essentials/` | `bforartists-assets` | ✅ read | [Online Essentials](https://github.com/Bforartists/Bforartists/wiki/Online-Essentials-Asset-Library) |
| 🗂️ Git LFS | `https://lfs.bforartists.com/bforartists` | `bforartists-lfs` | ✅ read, 🔒 write | [Git LFS (Self-Hosted)](https://github.com/Bforartists/Bforartists/wiki/Git-LFS-Self-Hosted) — 🚧 planned, [#6922](https://github.com/Bforartists/Bforartists/issues/6922) |
| 🧩 Extensions | `extensions.blender.org` (unchanged) | — | — | Not hosted by us. `extensions.bforartists.com` → `bforartists-extensions` is reserved for later. |
| 🌐 Website | `bforartists.com` | — | — | Webflow |

DNS for `bforartists.com` is managed in **Cloudflare** (Network Solutions only holds the nameservers).

---

## 🔑 Access & credentials

> 🔒 **Downloading is public. Uploading, replacing or deleting files needs credentials.** You need access to the Bforartists Cloudflare account, or an R2 token created for you by someone who has it. Without one, nothing in this chapter will work, and that is by design. Ask a maintainer (via [#6924](https://github.com/Bforartists/Bforartists/issues/6924) or the dev chat). **Never share your token.** Each maintainer gets their own.

- **Cloudflare dashboard:** the Bforartists Cloudflare account (ask an owner for access). R2 lives under **Storage & databases → R2 Object Storage**.
- **Uploads use R2 API tokens**, one per maintainer, created in **R2 → Manage API tokens → Create Account API token**:
  - Permission: **Object Read & Write**. Note that this also allows **deleting** files, and deleting is permanent. If someone only needs to check or download files, ask for an **Object Read only** token instead.
  - Scope: **only the buckets you need** (e.g. `bforartists-downloads`, `bforartists-assets`)
  - Keep the **Access Key ID** + **Secret Access Key** in your password manager. Never commit them, never paste them in issues or chats.
  - A leaked token? Delete it in the same page and create a new one. Nothing else breaks.
- With a bucket-scoped token, `rclone lsd r2:` says **Access Denied**. That's expected: the token can't list *all* buckets. Use `rclone ls r2:<bucket>` instead.

### One-time rclone setup (Windows PowerShell)

```powershell
winget install Rclone.Rclone
# close and reopen PowerShell (or reload PATH):
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")

rclone config create r2 s3 provider=Cloudflare access_key_id=YOUR_KEY secret_access_key=YOUR_SECRET endpoint=https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com acl=private no_check_bucket=true

rclone ls r2:bforartists-downloads   # no error = working
```

`YOUR_KEY`, `YOUR_SECRET` and `YOUR_ACCOUNT_ID` come from your own token page (**R2 → Manage API tokens**; the endpoint is shown there as the S3 API URL). Don't paste real values into the wiki, issues or chat.

Linux/macOS: install rclone from your package manager, the rest is identical.

---

## 💵 Costs (approximate)

| Item | Price |
|---|---|
| R2 storage | $0.015 / GB-month (first 10 GB free) → ~100 GB of builds ≈ $1.35 / month |
| R2 downloads | **Free** (no egress fees) |
| R2 requests | First 10 million reads / month free |
| Contabo VPS | Monthly plan, independent of downloads |

Check usage monthly in **R2 → Overview**.

---

## 🧹 Cache

Cloudflare caches some files (images like `.webp`) at its edge. If you **replace a file with the same name**, purge it: **bforartists.com zone → Caching → Configuration → Purge Cache → Custom Purge** → paste the full URL. New file names never need a purge.
