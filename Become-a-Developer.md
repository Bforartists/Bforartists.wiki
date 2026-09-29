# Become a Developer — Quick Start

> 🚀 **Register, get access, and land your first pull request.**

This is the quick start for *development* (contributing code). If you just want to compile Bforartists for yourself, see the [Developer Quick Start](https://github.com/Bforartists/Bforartists/wiki/Developer-Quick-Start) build guide instead.

---

## 1. Register

The official way to register as a developer is here:

👉 **https://www.bforartists.de/get-involved/**

1. **Register on the official forum.**
2. **Ask to become a developer.** You can do this either:
   - **A.** In the forum, in the **Become a Developer** section — or just start a new thread in the **Bforartists Development** section.
   - **B.** By writing one of the admins or moderators a PM (you have this by signing up; you can write Reiner on the forums).

---

## 2. Developer Welcome Package

As a developer for Bforartists you get access to **commit to GitHub**, start discussions, commit code, and more.

There are **three GitHub repositories**:

| Repository | Contents | Link |
|------------|----------|------|
| 🧩 **Bforartists** | The source code and tracker | https://github.com/Bforartists/Bforartists |
| 📚 **Manual** | The documentation and reference manual | https://github.com/Bforartists/Manual |
| 🎨 **Files** | Publicity assets, icon files and press‑kit material | https://github.com/Bforartists/files |

---

## 3. Developer documentation

We also have developer documentation for building Bforartists, how to make icons, and how to work in the tracker.

- 🏗️ **Building** — [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists)
- 🧠 **Working in the tracker / pull requests** — [Pull Request Tutorial (PDF)](https://www.bforartists.de/data/tuts/pullrequest_tutorial.pdf) *(important reading)*
- 🔀 **Git conventions** — [Git Workflow & Know-How](https://github.com/Bforartists/Bforartists/wiki/Git-Workflow)

---

## 4. The workflow at a glance (Gitflow)

Our general workflow is based on **Gitflow**.

### Preliminary workflow

1. Want a feature or a fix? **Create a task** and assign the **`Feature Request`** tag (or start a discussion in the discussion tracker).
2. When the task or discussion is **accepted by one of the core devs** (Iyad, Draise or Reiner) it becomes a **`Task`** to do.
3. Once it's a task, it becomes the basis for **branching, committing and doing a pull request**.

### What a good task contains

- 🖼️ **An image, always** — a mockup or a screenshot of the problem in the GUI. Images speak a thousand words, so start there.
- 🏷️ **A title** starting with the editor, then the mode, then the feature to fix.
  - e.g. `3D View - Edit Mode - Make and assign icon for new operator`
- 📝 **A description** of the problem.
- ✅ **A solution or plan of action** to resolve it.

### Commit flow (task → merge)

1. **Assign yourself** to a created task.
2. **Create a branch** from `master`, named with the `#number` of the task (e.g. `#3008`).
3. **Switch to the branch.**
4. **Do the code.**
5. **Compile** to make sure nothing is broken — the `lite` build is fine, since this is mostly GUI.
6. **Commit** with the `#number` of the task (e.g. `#3008` — *"Icon Sheet - A lost Icon has no name, added icon"*).
7. **Create a pull request.**
8. **Fix anything that would conflict** (if any).
9. **Update documentation** — or create a documentation‑update task with a screenshot of the change in the **Manual** repository tracker.
10. **Close the task** after the commit and label it **`Fixed`**.

When the pull request is clean, it is merged to `master`, and you repeat the process.

> 💡 **Best practice:** branch per new task, and focus on **one task at a time** for clean and efficient code management. Every task should get documentation — thanks for the attention to detail!

---

## 5. Next steps

- 🧠 [Git Workflow & Know-How](https://github.com/Bforartists/Bforartists/wiki/Git-Workflow) — branches, commits, PR titles and labels
- 🏗️ [Developer Quick Start](https://github.com/Bforartists/Bforartists/wiki/Developer-Quick-Start) — set up and build locally
- 📜 [Development Guide of Conduct, Rules and Guidelines](https://github.com/Bforartists/Bforartists/wiki/Development-Guide-of-Conduct,-Rules-and-Guidelines)
- 🐛 [Bug Reporting Guide](https://github.com/Bforartists/Bforartists/wiki/Bug-reporting-guide)
