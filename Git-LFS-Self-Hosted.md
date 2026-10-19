# Git LFS (Self-Hosted)

> 🗂️ **🚧 Planned — [#6922](https://github.com/Bforartists/Bforartists/issues/6922).** How Bforartists will store its Git LFS files on its own server instead of GitHub, and what changes for developers.

Large files in the repository (`.blend`, images, libraries, test files; see `.gitattributes`) use **Git LFS**. Git keeps only small *pointer* files; the real files live on an LFS server. Today that is GitHub, which bills storage and bandwidth (≈ $25+/month). Server 2.0 moves the **LFS files only**. The code, issues and PRs stay on GitHub.

---

## 🧭 Design

```
git clone / pull / push
        │  (pointers)                         (LFS files)
        ▼                                          ▼
   GitHub repo  ◀─────────────▶  lfs.bforartists.com  (Cloudflare Worker)
                                       │ hands out short-lived links
                                       ▼
                                 R2 bucket bforartists-lfs  (private)
```

| | |
|---|---|
| 🌐 Endpoint | `https://lfs.bforartists.com/bforartists` |
| 👀 Download | **Anonymous**: anyone can clone, like today |
| ✍️ Upload | **Anyone with write access to the GitHub repo**, using their own GitHub login. No separate tokens, nobody hands out access |
| 💵 Cost | R2 storage only (~$0.015/GB-month), downloads free |
| 🛠️ Maintenance | No server to patch: the Worker is a single small script |

The Worker never carries file data itself. It answers Git LFS's "where is this file?" question with a presigned R2 link, and Git downloads/uploads directly from R2.

### 🔐 Who can upload: GitHub decides

There is **no separate LFS account or token system**. GitHub stays the single place where access is managed:

1. On upload, Git sends your **GitHub username + GitHub token** to `lfs.bforartists.com`.
2. The Worker asks GitHub: *"does this token have push access to `Bforartists/Bforartists`?"* (`GET /repos/Bforartists/Bforartists` → `permissions.push`).
3. Yes → upload allowed. No → `403`. The answer is cached for ~10 minutes; the token itself is never stored.

So:
- ✅ Added to the GitHub team with write access → can upload LFS files immediately, no one else involved.
- ❌ Removed from the team → LFS upload access ends within ~10 minutes.
- 👀 Downloading needs no login at all.

---

## ⚙️ Repository config

A `.lfsconfig` file in the repo root (committed, so everyone gets it):

```ini
[remote "origin"]
	lfsurl = https://lfs.bforartists.com/bforartists
```

Why `remote.origin.lfsurl` and **not** `lfs.url`: `lfs.url` would override *every* remote, including `blender`. The weekly merge script fetches Blender's LFS files from `blender` (projects.blender.org), so that remote must keep its own LFS server.

---

## 👩‍💻 For developers

**Cloning and pulling: nothing changes.** `git clone`, `git pull`, `make update` work as before; LFS files now come from `lfs.bforartists.com`.

**Pushing LFS files (anyone with write access on GitHub):** you log in with your **GitHub** account. Pick one of these, once per computer:

**Option A: GitHub CLI (simplest, no token to copy)**

If you already use `gh` (`gh auth login`), tell Git to reuse its login for the LFS server (the token is only sent to `lfs.bforartists.com`). Note that `gh`'s token is broader than a fine-grained one; prefer Option B if you want the least access:

```bash
git config --global credential.https://lfs.bforartists.com.helper "!f() { echo username=$(gh api user --jq .login); echo password=$(gh auth token); }; f"
```

**Option B: a GitHub token**

1. GitHub → *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate*.
2. Repository access: **Only select repositories → Bforartists/Bforartists**. Permissions: leave the defaults (*Metadata: read*). No extra permissions are needed: the server only checks *who you are*; your write access comes from your role on the repo.
3. On your first LFS push, Git asks for credentials: **username** = your GitHub username, **password** = the token. Git Credential Manager remembers it.

To reset the stored login on Windows: *Credential Manager → Windows Credentials → `git:https://lfs.bforartists.com`* → remove.

**Remote names matter:** the config applies to the remote called `origin`. If your Bforartists remote has another name, rename it (`git remote rename <name> origin`) or add the same `lfsurl` line for that name in `.git/config`.

**Outside contributors (forks, no write access):** they can't upload LFS files to our server directly. A maintainer who reviews the PR uploads its LFS files with `git lfs push origin <pr-branch>` after checking it out. Could be automated later with a GitHub Action (#6922).

---

## 🔀 Weekly Blender merge

`tools/utils/bforartists_merge_blender.py` keeps working unchanged:

1. `git lfs fetch blender main` → from Blender's LFS (its own remote)
2. `git lfs fetch origin master` → from `lfs.bforartists.com`
3. merge, `git lfs checkout`, `git lfs fsck`
4. `git push origin merge-weekNN` + `git lfs push --all origin merge-weekNN` → uploads any new upstream LFS files to **our** server (your normal GitHub login, as above)

---

## 🚚 One-time migration (maintainer, planned)

```powershell
cd C:\3D_Stuff\Bforartists_sync
git lfs fetch --all origin                      # 1. download every LFS file ever committed (from GitHub)
git config remote.origin.lfsurl https://lfs.bforartists.com/bforartists
git lfs push --all origin                       # 2. upload all of them to the new server
git lfs fsck                                    # 3. check integrity
```

Then: PR adding `.lfsconfig` → test a fresh clone on Windows, Linux and macOS → merge → keep GitHub LFS for an overlap period → reduce the GitHub data packs.

---

## 🧯 Troubleshooting (will grow after launch)

| Symptom | Fix |
|---|---|
| Files are tiny text files starting with `version https://git-lfs` | LFS files not downloaded: `git lfs pull` |
| `401` on push | No or expired GitHub login: reset the stored credential (above), or run `gh auth login` again (Option A) |
| `403` on push | Your GitHub account has no write access to `Bforartists/Bforartists`. Ask an org owner to add you to the team. |
| Merge script LFS errors from `blender` | Check `git config --get remote.blender.lfsurl` is empty, and that `.lfsconfig` has no `lfs.url` |
