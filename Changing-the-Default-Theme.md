# Introduction
To do changes to the default theme, you have to recompile them to the repository. 
The theming is _not _stored in the `startup.blend`. But needs to be recreated from the `userpref.blend` file.

WARNING: Do _not_ edit the theme files nor merge to the theme files by hand. Always re-generate. 

## Steps
**1. Save the theme to disk from the theme Editor in the User Preferences.**

The Add Preset button does this then saves it in to the user preferences folder. 

**2. Copy the theme file to the repository**

Grab the `*.xml` from the appdata folder in the preferences folder, and replace the one in the repository at `\scripts\presets\interface_theme` with the new one.

**3. Save the `userpref.blend` and copy to repository**

To change the built-in factory presets you need to save a `userpref.blend,` then copy it into the repository at `\tools\utils` to later compile the theme into the repository.

**4. Then open the `blender_theme_as_c.py` file, and follow the instructions there.**

This script recreates the `userdef_default_theme.c` in the `\release\datafiles\userdef` from the copied `userpref.blend` for factory resets of the theme.

**5. Run Script to compile the new theme**

Open terminal, and navigate to the utils folder, then run script from terminal.

Note: Windows does not auto detect the required python version. So with windows the useage in the console bellow.

**Windows:**

`py -3 blender_theme_as_c.py userpref.blend`

If you just have python 3 installed:

`python blender_theme_as_c.py userpref.blend`

**Linux:**

`python3 blender_theme_as_c.py userpref.blend`

**6. Compile Bforartists, remove user preferences to test, then test build to confirm changes**

### Notes from instruction in file:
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