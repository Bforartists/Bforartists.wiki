1. Download the installer from AMD: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html
2. Double click the installer
3. Wait for it to load and set the install location to a path that does not contain spaces (for example `C:\ROCm`) **VERY IMPORTANT**  
   <img src="https://github.com/Bforartists/Bforartists/assets/25552173/4c65d2e1-851e-4b80-8a5b-e22024e64b94" width="100%">
4. Install [scoop](https://scoop.sh/) (we need scoop to install perl which is needed by the HIP compiler), use PowerShell to run these
   ```pwsh
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
   ```
5. Install perl
   ```pwsh
   scoop install perl
   ```