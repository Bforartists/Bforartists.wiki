# Merging Blender into Bforartists

> 🔀 **Routine merge of upstream Blender — now automated by a script.**

Bforartists is a fork of Blender. To keep the fork alive, upstream Blender is merged in regularly — **at least once a week is recommended**. The mechanical steps are automated by [`tools/utils/bforartists_merge_blender.py`](https://projects.blender.org/blender/blender/src/branch/main/tools/utils) (*Bforartists repo: `tools/utils/bforartists_merge_blender.py`*); you only step in to resolve conflicts.

> 💡 New to this? Do the **one-time environment setup** first, then run the script weekly.

---

## 1. One-time environment setup

The script expects a specific environment. Set it up once per clone.

### Prerequisites

- **Git** and **Git LFS** installed (`git lfs version`)
- A **clean working tree** (no uncommitted changes — commit or stash them)
- Two remotes: **`origin`** = Bforartists, **`blender`** = upstream Blender
- A local **`main`** branch that tracks **`blender/main`**

### Set up the clone

```bash
git clone https://github.com/Bforartists/Bforartists.git
cd Bforartists

# Add upstream Blender as a remote
git remote add blender https://projects.blender.org/blender/blender.git
git fetch blender

# Create a local 'main' branch tracking blender/main
git checkout -t blender/main

# Enable LFS and pull libraries, submodules and LFS files
git lfs install
make update
```

### Verify the setup

```bash
git remote -v                                   # should list 'origin' and 'blender'
git rev-parse --abbrev-ref main@{upstream}      # should print: blender/main
git lfs version                                 # should print a version
```

> ⚠️ If your remotes are named differently, pass `--origin-remote <name>` and `--blender-remote <name>` to the script.

---

## 2. Routine merge

From the repository root, on a clean tree:

```bash
python tools/utils/bforartists_merge_blender.py --week-number 39
```

Use the current **ISO week number** — it names the branch `merge-week39`.

### What the script does

```mermaid
graph TD
    P1["1. Preflight<br/>(repo, remotes, clean tree, LFS)"] --> P2["2. Update BFA master<br/>fetch, pull --rebase, make update"]
    P2 --> P3["3. Create branch<br/>merge-weekN from master"]
    P3 --> P4["4. Update Blender main<br/>reset --hard, pull --rebase, make update"]
    P4 --> P5["5. Pre-fetch LFS objects<br/>(cache only)"]
    P5 --> P6["6. Merge blender/main<br/>⏸ pause on conflicts"]
    P6 --> P7["7. LFS checkout<br/>Blender first, then BFA bias"]
    P7 --> P8["8. Status report<br/>+ next steps"]
```

| Phase | What happens |
|-------|--------------|
| **1. Preflight** | Verifies you are in the repo, both remotes exist, the tree is clean, Git LFS is present, and the branch name is free. Shows a summary and asks to confirm. |
| **2. Update BFA master** | `git fetch --all --prune`, fetch tags, checkout `master`, `pull --rebase`, `make update`, clean submodules. |
| **3. Create branch** | Creates `merge-week{N}` from `master`. |
| **4. Update Blender main** | Checkout local `main`, `reset --hard blender/main`, `clean -fd`, `pull --rebase`, `make update`, clean submodules. |
| **5. Pre-fetch LFS** | Downloads LFS objects from both remotes into the cache (no working-tree changes). |
| **6. Merge** | Merges `blender/main` into the branch. **If there are conflicts it pauses** and asks you to resolve them (see below). |
| **7. LFS checkout** | Checks out Blender LFS files first, then Bforartists LFS files — so the **BFA versions win** for shared files (the "BFA bias"). |
| **8. Status report** | Prints commit counts vs both remotes, submodule and LFS status, and the next steps. |

### Options

| Flag | Purpose |
|------|---------|
| `--week-number N` / `-w N` | **(required)** Week number → branch `merge-weekN` |
| `--blender-remote NAME` | Upstream remote name (default: `blender`) |
| `--origin-remote NAME` | Bforartists remote name (default: `origin`) |
| `--force` / `-f` | Skip the confirmation prompt |
| `--dry-run` | Simulate the whole process without making changes |
| `--skip-master-update` | Skip Phase 2 (update BFA master) |
| `--resume` | Resume after you have resolved conflicts manually (skips setup phases, continues at LFS checkout) |

---

## 3. Resolving conflicts

The merge is the one part that still needs a human. When the script hits conflicts it lists them and pauses:

```
⚠  MERGE CONFLICTS — 12 files
    → Resolve all conflicts now (edit files + git add)
    → Type 'ok' and press ENTER when ready to continue
```

**Workflow:**

1. Resolve each conflicted file (a 3-column diff tool such as [Meld](https://meldmerge.org/) is easiest: left = HEAD/Bforartists, middle = combined, right = incoming Blender).
2. `git add` each resolved file.
3. Type **`ok`** in the script to continue — it verifies no conflicts remain, then runs the LFS checkout.

**Or** resolve them outside the script, then resume:

```bash
# ... resolve + git add ...
python tools/utils/bforartists_merge_blender.py --week-number 39 --resume
```

### Bias: when in doubt, favour Bforartists (HEAD)

- **Interface files** → bias toward **Bforartists (HEAD)**.
- **Core architecture** → usually safe to take Blender's side, but review anything that touches our changes.
- Watch for our work markers when resolving: `#BFA`, `#bfa`, `"bforartists"`, `/*bfa*/`, `/* BFA */`, `// bfa`.

### Known troublemakers

| File / area | Handling |
|-------------|----------|
| `space_3dview.py` | Most-changed file — often easiest to revert to HEAD and **splice in** Blender's changes manually. |
| `rna_nodetree.cc` | Always conflicts (icons in node headers vs footer) — do a **snapshot comparison** and splice. |
| `userdef_default_theme.c` | **Never merge** — regenerate from `Bforartists.xml` (see [Changing the Default Theme](https://github.com/Bforartists/Bforartists/wiki/How-to-Change-the-Default-Theme)). |
| Also check | `space_squencer.py`, `space_time.py`, `space_dopesheet.py`, `space_graph.py`, `versioning_userdef.cc`, `UI_icons.hh`, build-file paths, menu order in Python interface files. |
| Submodules / addons | Merge changes into `scripts/addons_core` and compare addons so our edits survive. |

> 💡 **Snapshot comparison:** keep a copy of the Blender clone from last week's merge. Comparing last week's Blender against this week's shows exactly what changed upstream, without digging through the commit log. See the [Archived manual workflow](https://github.com/Bforartists/Bforartists/wiki/Archived-Manual-Blender-Merge) for the full technique.

---

## 4. After the merge

The script prints these next steps:

```bash
git log --oneline --graph                    # 1. Review the merge
make                                         # 2. Build and test (\make on Windows)
git push origin merge-week39                 # 3. Push the branch
git lfs push --all origin merge-week39       # 4. Push LFS objects
```

Then open a pull request into `master`. Once the GitHub Actions builds pass (macOS, Linux and Windows), merge it.

---

## 5. Legacy / manual workflow

If you need to do the merge by hand — or want the detailed LFS-bias PowerShell scripts and the full conflict-resolution reference — see **[Archived: Manual Blender merge workflow](https://github.com/Bforartists/Bforartists/wiki/Archived-Manual-Blender-Merge)**.

---

## Related

- 📝 [Weekly Reports & Documentation](https://github.com/Bforartists/Bforartists/wiki/Weekly-Reports) — report what changed and document it for users
- 🧠 [Git Workflow & Know-How](https://github.com/Bforartists/Bforartists/wiki/Git-Workflow) — branches, commits and PR conventions
- 🔧 [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) — build, LFS and merge problems
- 🎨 [Changing the Default Theme](https://github.com/Bforartists/Bforartists/wiki/How-to-Change-the-Default-Theme) — regenerating theme files after a merge
