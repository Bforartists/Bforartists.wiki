> 📝 *Formerly titled `Batch Script Rendering ‐ Windows` (contained a non-ASCII hyphen) — renamed to a Windows-safe page title.*

To render multiple files and multiple scenes using a script, use this template.

1. Copy and paste the code below into a text editor
2. Edit the brackets with the correct paths and scene name
3. Save the file with the extension *.bat 
4. Double click to run

**Note:** Make sure you have your scene settings set in the source file with the correct file output. You can alternatively define file path outputs in the batch file also. 

For more information, please refer to this [link to Blender Documentation](https://docs.blender.org/manual/en/latest/advanced/command_line/render.html)

```
REM Set the renderer path and filename:
SET PATH="[path to bforartists install]"
SET FILENAME1="[path to blend file].blend"

REM Render Preview:

bforartists -b %FILENAME1% -S [scenename] -j 100 -a

REM Full Preview:

bforartists -b %FILENAME1% -S [scenename] -j 1 -a

pause


```