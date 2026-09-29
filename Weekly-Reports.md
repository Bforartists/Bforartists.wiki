# Weekly Reports & Documentation

> 📝 **What to report each week, and what to hand to the user documentation.**

Keeping the community informed and the manual up to date is part of maintaining the fork. Two tools and one habit cover it:

- [`tools/utils/weekly_report.py`](https://projects.blender.org/blender/blender/src/branch/main/tools/utils) — generates a **weekly changelog** from the Blender git history.
- The **Manual** repository — where user-facing changes must be documented.
- 📸 **Take screenshots as you go.** They are the hardest thing to reconstruct later.

---

## 1. Generate the weekly report

Run from the repository root:

```bash
python tools/utils/weekly_report.py                      # last 7 days (remote mode)
python tools/utils/weekly_report.py --since 2026-09-21 --until 2026-09-28
python tools/utils/weekly_report.py --repo /path/to/blender   # use a local clone
python tools/utils/weekly_report.py --show-all           # include fixes/cleanups too
```

### What it does

It scans Blender commits in a date range and produces a **devtalk-style markdown report**. The default is the **last 7 days**.

By default it **filters out the noise** — bug fixes, cleanups, refactors, test-only changes, performance-only changes and trivial edits — so the report highlights **new features and human-readable improvements**, grouped by module (Animation, Cycles, EEVEE, Geometry Nodes, UI, …) with emojis.

Each entry is a level‑3 heading with links to the commit (and PR/issue where found), the author, and the first paragraph of the commit body as a description.

### Options

| Flag | Purpose |
|------|---------|
| `--since DATE` | Start date (`YYYY-MM-DD` or relative like `"7 days ago"`). Default: 7 days before `--until` |
| `--until DATE` | End date (`YYYY-MM-DD`). Default: today |
| `--repo PATH` | Use a local Blender clone instead of the shallow auto-clone |
| `--remote-url URL` | Override the remote repo URL |
| `--show-all` | Include fixes, cleanups and refactors (inclusive mode) |
| `--output PATH` / `-o` | Output file path |
| `--print` / `-p` | Also print the report to stdout |

### Output

The report is **auto-saved** to `tools/utils/reports/weekly-report-<since>__<until>.md`, for example:

```
tools/utils/reports/weekly-report-2026-09-21__2026-09-28.md
```

> 💡 With no `--repo`, the tool clones a shallow, blobless copy of Blender (**metadata only, ~1.2 MB**) and fetches just the requested date range — so you don't need a full clone on hand.

---

## 2. What to report

Read the generated report and turn it into the **weekly communication** for the project (devtalk / forum / Discord). Focus on:

- ✨ **New features and user-visible improvements** — this is what the report surfaces by default.
- 🌀 **Renderer changes** (Cycles, EEVEE, GPU) — these generate the most interest.
- 📐 **Geometry Nodes / nodes / modeling** additions.
- 🎛️ **UI and workflow changes** artists will notice.
- 🪟 **Platform** changes (Windows, macOS, Linux packaging).

**Skip** the things the tool already filters — pure fixes, cleanups, refactors and tests — unless a fix is significant enough to call out explicitly (then use `--show-all` to see it).

### 📸 Take screenshots — always

**Images speak louder than commit messages.** When you review the report, capture a screenshot or short capture for anything visual:

- A **before/after** for UI or workflow changes.
- The **new feature in action** (a node graph, a panel, a render result).
- The **menu / location** where an artist would find it (editor → mode → menu).
- For renderer changes, a **sample render** if practical.

Document them with: **where** (Blender → editor → menu), **state** (what's set up), and **callouts** (numbered points). Add them to the report and to the manual entry. Recreating screenshots weeks later is painful — grab them while the change is fresh.

---

## 3. What to document for the user

Not every commit needs the manual — but every **user-facing** change does. Use the report to build a documentation to-do list:

### Needs a manual entry ✏️

- New or changed **operators, tools, panels, menus**.
- New **options, preferences or settings**.
- Changed **default behaviour** or keyboard shortcuts.
- New **nodes, modifiers, or render features**.
- Anything an artist must *know about* to use the new build.

### Usually no manual entry needed 🚫

- Internal refactors and cleanups.
- Pure bug fixes that restore documented behaviour.
- Build system / CI / packaging changes (dev docs only).
- Performance-only changes with no interface impact.

### How to file it

1. Find the relevant manual page in the **Manual** repository.
2. Update the text and add your screenshots.
3. If you can't update it immediately, **create a task** in the Manual repository tracker and attach the screenshot, so the information isn't lost.

> 💡 A good rule of thumb: *if a Bforartists artist would notice it, document it.* The full release documentation process is in [Preparing Documentation for a Release](https://github.com/Bforartists/Bforartists/wiki/How-to-prepare-documentation-for-a-release).

---

## Related

- 📚 [Preparing Documentation for a Release](https://github.com/Bforartists/Bforartists/wiki/How-to-prepare-documentation-for-a-release)
- 🔀 [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists) — where you'll spot upstream changes to report
- 🚀 [Become a Developer](https://github.com/Bforartists/Bforartists/wiki/Become-a-Developer)
- 🏅 [Credits Page](https://github.com/Bforartists/Bforartists/wiki/Bforartists-Credits-page)
