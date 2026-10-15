# Compiling Theme Changes

> 🎨 **Change the default Bforartists theme and compile it back into the repository.**

The default theme is **not** stored in `startup.blend`. It is compiled into the build from C source, so changing it means regenerating that source from a saved `userpref.blend`. Two files have to be updated together:

| File | Purpose |
|------|---------|
| `scripts/presets/interface_theme/Bforartists.xml` | The **theme preset** users can pick in the Theme editor |
| `release/datafiles/userdef/userdef_default_theme.c` | The **factory default** theme, used on first launch and on *Load Factory Settings* |

> ⚠️ **Never edit or hand-merge the theme files.** Always regenerate them with the steps below. This applies to Blender merges too: see [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists).

> 💡 The steps use Windows paths and the Windows command prompt. The workflow is the same on Linux; only the Python command differs (see [step 5](#5-run-the-script)).

---

## 0. Prerequisites

- A **clean, up-to-date build** of Bforartists.
- **Python 3** with `pip`, plus the `zstandard` module (the script needs it to read compressed `.blend` files):

  ```
  python -m pip install zstandard
  ```

---

## 1. Save the theme from the Theme editor

1. Open the build and go to **Preferences → Themes**.
2. Make your theme changes.
3. Use the **Save** (add preset) button and name the preset **`Bforartists`**.

This writes a `Bforartists.xml` preset into the `scripts/presets/interface_theme/` folder of your user preferences folder (under `%APPDATA%` on Windows).

---

## 2. Copy the preset into the repository

Replace the preset in the repository with the one you just saved:

```
scripts/presets/interface_theme/Bforartists.xml
```

---

## 3. Save `userpref.blend` and copy it into the repository

The factory default theme is generated from a `userpref.blend`, not from the XML.

1. Save the preferences, which writes `userpref.blend` into the `config` folder of your user preferences folder.
2. Copy it into the repository, replacing the existing one:

   ```
   tools/utils/userpref.blend
   ```

---

## 4. Read the script instructions

Open `tools/utils/blender_theme_as_c.py` and check the instructions at the top of the file. The Bforartists section looks like this:

```
################## BFORARTISTS ########################
bfa - first navigate to the utils folder. Create a new userpref.blend and replace the one here.
- Open console, and navigate to the utils folder.
- windows does not auto detect the required python version. So with windows the useage in the console is as follow:
	py -3 blender_theme_as_c.py userpref.blend
or if you just have python 3 installed
	python blender_theme_as_c.py userpref.blend

And at Linux
python3 blender_theme_as_c.py userpref.blend
You can also define the full path to the updated userpref.blend as mentioned above.
```

The script reads `userpref.blend` and **regenerates** `release/datafiles/userdef/userdef_default_theme.c`.

---

## 5. Run the script

Open a terminal and navigate to the utils folder:

```
cd tools\utils
```

Then run the script for your platform.

**Windows.** Windows does not pick the right Python version automatically, so use the `py` launcher:

```
py -3 blender_theme_as_c.py userpref.blend
```

If Python 3 is the only Python installed, this also works:

```
python blender_theme_as_c.py userpref.blend
```

**Linux:**

```
python3 blender_theme_as_c.py userpref.blend
```

> 💡 You can also pass the **full path** to the updated `userpref.blend` instead of copying it into `tools/utils` first.

---

## 6. Compile and test

1. **Compile Bforartists** so the new `userdef_default_theme.c` is built in.
2. **Remove (or rename) your user preferences folder** so the build starts with factory settings.
3. Launch the build and confirm the default theme shows your changes.
4. Commit `Bforartists.xml`, `userpref.blend` and `userdef_default_theme.c` together. Use the `Theme:` prefix in the commit or PR title (see [Git Workflow](https://github.com/Bforartists/Bforartists/wiki/Git-Workflow)).

---

## 🐛 When old theme settings crash the build

Theme settings from an older version (for example after a Blender merge adds or removes theme properties) can crash the build or stop it compiling. To recover:

1. **Reset `userdef_default_theme.c` to Blender's version** of the file.
2. **Compile** Bforartists.
3. Start the build, load a **backup of `Bforartists.xml`** in the Theme editor, then **regenerate** the theme by following steps 1–6 again.

---

## Checklist

- [ ] `zstandard` installed
- [ ] Theme saved as the `Bforartists` preset from **Preferences → Themes**
- [ ] `scripts/presets/interface_theme/Bforartists.xml` replaced
- [ ] `tools/utils/userpref.blend` replaced
- [ ] `blender_theme_as_c.py` run, `userdef_default_theme.c` regenerated
- [ ] Build compiled and tested with fresh preferences
- [ ] All three files committed together

---

## Related

- 🔀 [Merging Blender into Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance-Merging-Blender-into-Bforartists): `userdef_default_theme.c` is never merged
- 🐛 [Troubleshooting: Theme problems](https://github.com/Bforartists/Bforartists/wiki/Troubleshooting#-theme-problems)
- 🎨 [Adding & Designing Icons](https://github.com/Bforartists/Bforartists/wiki/Adding-Icons)
- 🏗️ [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists)
