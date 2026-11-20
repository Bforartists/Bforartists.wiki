# Git Workflow & Know-How

> 🧠 **The Gitflow conventions, commit/PR titles and labels used in Bforartists — plus the everyday Git commands you'll need.**

This chapter is the Git companion to [Become a Developer](https://github.com/Bforartists/Bforartists/wiki/Become-a-Developer). It covers how we branch, commit and open pull requests, and doubles as a quick reference for common Git commands.

---

## Repositories & remotes

Bforartists maintainers typically work with **two remotes**: `origin` (Bforartists) and `blender` (upstream Blender). Contributors who are not core maintainers usually work with a **fork** as their push remote.

```bash
git remote -v                 # list remotes
git fetch --all               # get latest from all remotes
git remote add blender https://projects.blender.org/blender/blender.git   # add upstream
```

---

## Branching model (Gitflow)

- **`master`** holds stable, released code — never commit straight to it.
- **One branch per task**, named after the task number, e.g. `#3008`.
- Do focused work, then open a **pull request** back to `master`.

```bash
git checkout master           # start from the stable branch
git pull                      # make sure it's up to date
git checkout -b "#3008"       # create and switch to the task branch
```

> 💡 The `#3008` names here are the identifier of the tracker task. Create a branch for **every** new task and finish one task before starting the next.

---

## Commit flow (task → merge)

1. Assign yourself to the task.
2. Create a branch from `master` using the task `#number`.
3. Switch to the branch.
4. Do the code.
5. Compile to confirm nothing is broken (`lite` is fine for mostly‑GUI work).
6. Commit with the `#number` in the message.
7. Create a pull request. To compile it on all platforms, comment `build` on it (see [Pull Request Test Builds](https://github.com/Bforartists/Bforartists/wiki/Pull-Request-Test-Builds)).
8. Resolve any conflicts.
9. Update documentation (or open a docs task in the **Manual** tracker).
10. Close the task and label it **`Fixed`**.

---

## Commit & pull request titles

### Pull request title

```
[Type tag:] [Editor > Context > Location] - [Task Title] [#Task No]
```

*or*, automatically generated from the task or commit message and then corrected by the reviewer.

### Commit title

Free reign — commits are **squashed** on merge. Or, conventionally:

```
[Type tag:] [Commit Title] [#Task No.]
```

### 🏷️ Types (tags)

| Tag | Use for |
|-----|---------|
| **Fix:** | Bug fixes |
| **Clean:** | Cleanup / refactor |
| **Feat:** | New features |
| **Icon:** | Icon work |
| **Theme:** | Theme changes |
| **Asset:** | Asset changes |
| **Merge:** | Merge commits |

---

## Everyday Git command reference

| Task | Command |
|------|---------|
| See what's changed | `git status` |
| Stage everything | `git add .` |
| Commit | `git commit -m "[Fix:] ... [#3008]"` |
| List branches | `git branch` |
| Switch branch | `git checkout <branch>` / `git switch <branch>` |
| Update with a linear history | `git pull --rebase` |
| See history | `git log --oneline --graph` |
| See a diff | `git diff` |
| Temporarily shelve work | `git stash` / `git stash pop` |
| Discard local changes | `git reset --hard` |
| Remove untracked files | `git clean -fd` |
| Push a branch | `git push -u origin "#3008"` |
| Bring a single commit across | `git cherry-pick <sha>` |
| Abort a merge | `git merge --abort` |

### Submodules

```bash
git submodule foreach --recursive git reset --hard
git submodule foreach --recursive git clean -fd
git submodule foreach --recursive git checkout main
git submodule foreach git pull --rebase origin main
```

### Git LFS

```bash
git lfs fetch --all
git lfs checkout
git lfs fsck
git lfs ls-files
```

---

## Resolving conflicts

- Resolve with a bias toward **Bforartists (HEAD)** for interface‑related files.
- Use a three‑column diff tool (e.g. [Meld](https://meldmerge.org/)) — left = HEAD, middle = combined, right = incoming.
- `space_3dview.py`, `rna_nodetree.cc` and theme files are the usual troublemakers.

See [Troubleshooting](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting) and the full merge workflow in [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists). Weekly reporting and user documentation are covered in [Weekly Reports & Documentation](https://github.com/Bforartists/Bforartists/wiki/Weekly-Reports).

---

## Tips

- 🔀 Branch for every task; keep `master` clean.
- 🎯 One task at a time — smaller, focused commits are easier to review.
- 📚 Every task should get documentation.
- 🔁 Pull with `--rebase` to keep a flat, linear history.
- 🧹 If a build misbehaves, clean the submodules (see above) — dirty submodules cause most mystery breakage.
