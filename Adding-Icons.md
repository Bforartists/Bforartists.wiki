# Adding & Designing Icons

> 🎨 **Design a new icon, register it, and use it in Python or C.**

Bforartists uses SVG icons, compiled into the executable at build time. Adding one takes an SVG file plus **two small registration edits**.

> 📐 **Icon size:** icons are **SVG (vector)**, and are usually authored at **1500 × 1500 px**. The SVG scales cleanly, so this is a drawing canvas — not a hard raster limit. But icons usually default to 16px as a default drawing size.

---

## 1. Design shorthand

Keep these rules in mind when drawing a new icon (in Inkscape, Illustrator, etc.):

1. **Form first.** Aim for a clear **target form / silhouette** — it must be readable at small sizes. Then apply color, then line (the Bforartists line weight is around **50 px** at the 1500 px canvas).
2. **Secondary element.** If the icon needs a modifier, put a **secondary icon at roughly 30–40 % size in the bottom-right** corner.
3. **Base on existing icons.** Don't start from zero — copy an existing icon of the same family and adapt it. This keeps stroke, proportions, and style consistent.
4. **Use the contextual color coding.** Match the established palette. Look at the existing icons for reference:

   ```
   release/datafiles/icons_svg/
   ```

> 📄 A full visual walkthrough is in the official tutorial:
> **[Icontutorial Inkscape (PDF)](https://www.bforartists.de/data/tuts/Icontutorial_Inskcape_1_and_higher.pdf)**
>
> 📖 Blender also documents icons in the [Developer Handbook — Icons](https://developer.blender.org/docs/handbook/design/toolkit/icons/).

### Monochrome vs color

There are two kinds of icon:

| Kind | Macro | Behaviour |
|------|-------|-----------|
| **Monochrome** | `DEF_ICON(NAME)` | Tinted by the theme — follows the UI text color. Best for most UI icons. This is a Blender default and usually should be used sparingly in Bforartists|
| **Color** | `DEF_ICON_COLOR(NAME)` | Drawn in its own colors, ignoring the theme tint. Use for color-coded icons (collection colors, VSE color tags, etc.). But must be designed with light and dark in mind. |

---

## 2. Add it to the build

### 2.1 Create the SVG

1. Create a **new SVG file** named after the icon, **lowercase with underscores**, e.g. `my_new_icon.svg`.
2. Save it into:

   ```
   release/datafiles/icons_svg/
   ```

### 2.2 Register it in `UI_icons.hh`

File: `source/blender/editors/include/UI_icons.hh`

Add the icon name in **ALL CAPS**, **in alphabetical order**, as a **color icon** by default:

```c
DEF_ICON_COLOR(MY_NEW_ICON)
```

(Use `DEF_ICON(MY_NEW_ICON)` instead if it should be theme-tinted — see the table above.)

> ⚠️ **Never reorder or remove existing entries.** Icon IDs are position-based and must stay static. In particular:
> - `DEF_ICON_COLOR(NONE)` must **stay at the top**.
> - `CHAR_NOTDEF`, `CHAR_REPLACEMENT` and `NOT_FOUND` must **keep their order**.

### 2.3 Register it in `CMakeLists.txt`

File: `source/blender/editors/datafiles/CMakeLists.txt`

Add the icon name **lowercase**, **in alphabetical order**, to the `SVG_FILENAMES_NOEXT` list:

```cmake
my_new_icon
```

> ⚠️ The same "don't change the order of the icons" rule applies — the list order defines the icon IDs. You'll see `# bfa - don't change the order of the icons` comments throughout the file marking sensitive spots.

Rebuild, and the icon is available by its uppercase name.

---

## 3. Use the icon

The icon is referenced by its **uppercase name**.

### Python

```python
# A button/operator with the icon
layout.operator("mesh.primitive_cube_add", icon='MESH_CUBE')

# A label with the icon
layout.label(text="My New Icon", icon='MY_NEW_ICON')

# In a menu entry
layout.operator("object.select_all", text="Select All", icon='SELECT_ALL')
```

### C

```c
/* A button with the icon (ICON_<UPPERCASE_NAME>) */
uiItemO(layout, "My New Icon", ICON_MY_NEW_ICON, "my.operator");

/* A plain icon button */
uiDefIconBut(block, UI_BTYPE_BUT, 0, ICON_MY_NEW_ICON, x, y, w, h, NULL, 0, 0, 0, 0, NULL);
```

> 💡 The C enum is the uppercase name prefixed with `ICON_` (e.g. `DEF_ICON_COLOR(MY_NEW_ICON)` → `ICON_MY_NEW_ICON`).

---

## 4. Checklist

- [ ] SVG drawn at ~1500 × 1500 px, based on an existing icon, using the project palette
- [ ] SVG saved lowercase with underscores into `release/datafiles/icons_svg/`
- [ ] Added `DEF_ICON_COLOR(NAME_IN_ALLCAPS)` (or `DEF_ICON`) to `UI_icons.hh` in order
- [ ] Added `name_in_lowercase` to `SVG_FILENAMES_NOEXT` in `editors/datafiles/CMakeLists.txt` in order
- [ ] Rebuild and confirm the icon appears
- [ ] Document the new icon/operator — see [Weekly Reports & Documentation](https://github.com/Bforartists/Bforartists/wiki/Weekly-Reports)

---

## Related

- 📄 [Icontutorial Inkscape (PDF)](https://www.bforartists.de/data/tuts/Icontutorial_Inskcape_1_and_higher.pdf)
- 📖 [Blender Developer Handbook — Icons](https://developer.blender.org/docs/handbook/design/toolkit/icons/)
- 🏗️ [Building Bforartists](https://github.com/Bforartists/Bforartists/wiki/Building-Bforartists)
- 🎨 [Changing the Default Theme](https://github.com/Bforartists/Bforartists/wiki/How-to-Change-the-Default-Theme)
- 📝 [Weekly Reports & Documentation](https://github.com/Bforartists/Bforartists/wiki/Weekly-Reports)
