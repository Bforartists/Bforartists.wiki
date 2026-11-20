# Pull Request Test Builds

> 🧪 **Ask GitHub to compile a pull request on Windows, Linux and macOS with a comment, and download the result to try it.**

When a pull request is open on the [Bforartists repository](https://github.com/Bforartists/Bforartists), a comment can start a build on GitHub Actions. You see whether it compiles on every platform, and with `upload` you get a zip to test, without a local build setup. The workflow is `.github/workflows/pr-build.yml`.

---

## Who can start a build

Only the repository **owner, members and collaborators** can start a build with a comment. Other contributors ask a maintainer to write the comment for them.

---

## Build commands

Write the command as a **new comment** on the pull request. It must start with `build`. The words after it are not case sensitive and can come in any order.

| Comment | What it does |
|---|---|
| `build` | Builds on all three platforms. No report comment, the results show as checks on the pull request. |
| `build all` | Builds on all three platforms and posts a report comment. |
| `build windows` | Builds on one platform only: `windows`, `linux` or `macos`. Posts a report comment. |
| `build windows lite` | Builds the **Lite** version, the fastest build. Good for a quick check of GUI work. |
| `build windows no-report` | Builds without a report comment. |
| `build windows upload` | Packages the build as a zip and uploads it, so it can be downloaded from the report. |
| `build windows + test_python` | After the build, starts Bforartists once and adds a cube, to check that the Python UI starts without a crash. |

You can combine the words, for example `build all lite upload + test_python`.

> ⚠️ A comment starts nothing when it has an unknown word, the same word twice, or more than one platform name. Without a platform name (for example `build lite`), all three platforms are built.

---

## Where to find the result

- ✅ The pull request shows a check per platform: **Build windows**, **Build linux** and **Build macos**. They are pending while the build runs, then pass or fail.
- 📋 With a report, the bot posts a comment with a table of the results. With `upload`, the table links the zip of each platform. The file names end in `-PR<number>` (`-lite-PR<number>` for Lite builds).
- 🛠️ You can also start a build by hand: open **Actions** on the repository and run the workflow of a platform.

---

## See also

- 🧠 [Git Workflow & Know-How](https://github.com/Bforartists/Bforartists/wiki/Git-Workflow): the task → branch → pull request flow
- 🏗️ [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists): build it on your own machine
