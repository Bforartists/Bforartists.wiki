This is all what is needed

1. Make a release build
2. Open a "Developer Powershell for VS 2022" from using start menu search (comes with Visual Studio installed)
![image](https://github.com/Bforartists/Bforartists/assets/25552173/b2193136-c395-41e5-9858-a19f54ac25d4)
3. Navigate to where you have the source code using the `cd` command
![image](https://github.com/Bforartists/Bforartists/assets/25552173/6dd05bec-6d68-445c-b7f1-dc0904d6d305)
4. Run the script using python (replace 4.1.1 with correct version)
`python.exe .\create_msix.py ..\bfa_build_windows_Release_x64_vc17_Release 4.1.1 store`
![image](https://github.com/Bforartists/Bforartists/assets/25552173/8eea92e8-5404-4307-80a4-44f5373e402c)
5. Upload the .msix (you can find in a directory called "msix" one directory above the source code to somewhere where I can download it, or if you have direct access to the Windows Store you can upload it there