> 📝 *Formerly titled `Windows: how to install HIP SDK and avoid common pitfalls` — renamed to a Windows-safe page title.*

1. Download the installer from AMD: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html
2. Double click the installer
3. Wait for it to load and set the install location to a path that does not contain spaces (for example `C:\ROCm`) **VERY IMPORTANT**  
   <img src="https://github.com/Bforartists/Bforartists/assets/25552173/cbcaff44-6592-46ce-942c-484c784c25e3" width="50%">

4. Install [scoop](https://scoop.sh/) (we need scoop to install perl which is needed by the HIP compiler), use PowerShell to run these
   ```pwsh
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
   ```
5. Install perl
   ```pwsh
   scoop install perl
   ```