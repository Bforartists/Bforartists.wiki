
Regarding the merge, every programmer with some experience with Git should be able to do it - but it can be labour intensive and crucial for the survival of the fork. What is time consuming is to learn what code is important for Bforartist so that you don’t accidentally erase what is built already - it is recommended someone do a merge atleast once a week. 

# Indice
### Preliminary Setup:
- **[Chapter 1 - Create Backup clones of both Blender and Bforartists](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#chapter-1---create-backup-clones-of-both-blender-and-bforartists)**
- [1. Clone and download the Bforartists Repository](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#chapter-1---create-backup-clones-of-both-blender-and-bforartists)
- [2. Clone and download the Blender Repository](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#2--clone-and-download-the-blender-repository)
- **[Chapter 2 - Prepare the working branch: sync_blender_main with both remotes](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#chapter-2---prepare-the-working-branch-sync_blender_main-with-both-remotes)**
- [1. Download another Bforartists clone (or your repository) to a folder called "sync_blender_main"](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#1--download-another-bforartists-clone-or-your-repository-to-a-folder-called-sync_blender_main)
- [2. Add the Blender remote repository to "sync_blender_master"](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#2--add-the-blender-remote-repository-to-sync_blender_master)
- 3. [Force Checkout the Blender main branch to have it local (for LFS)](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#3--get-all-the-lfs-files-to-the-repo-to-be-able-to-work)
- [3. "Make Update" of both remotes to get libraries and LFS files](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#3--get-all-the-lfs-files-to-the-repo-to-be-able-to-work)
- [4. ⚠️ If make Update fails, get all the LFS files to the repo manually to be able to work](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#3--get-all-the-lfs-files-to-the-repo-to-be-able-to-work)
- [5. ⚠️ If LFS continues to fail due to remote confusion, force download the LFS files for Blender/Bforartists with --skip-smudge](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#4--if-lfs-is-failing-due-to-remote-confusion-download-the-lfs-files-for-blenderbforartists-with---skip-smudge)
- [6. Check if LFS is all fine](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#5--check-if-lfs-is-all-fine)
- [7. Pull and Update Origin Master](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#6--pull-and-update-origin-master)
- [8. Pull and Update Blender Main](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#7--pull-and-update-blender-main)
- [9. Delete the build solutions from Chapter 1 - to  build from the "sync_blender_master" respository](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#8--delete-the-build-solutions-from-chapter-1---you-now-should-build-from-the-sync_blender_master)
- [10. Compile and test](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#9--compile-and-test)
### Merge:
- [**Chapter 03 - Routine Merge**](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#a--backup-clones-for-history-comparison-snapshots)
-  [A.  Backup Clones for history comparison snapshots](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#a--backup-clones-for-history-comparison-snapshots)
- [B.  Start clean and merge the Master into the working branch](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#b--start-clean-and-merge-the-master-into-the-working-branch)
- [1. Fetch latest changes from both remotes…](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#1--fetch-latest-changes-from-both-remotes)
- [2. Reset and clean the master branch.](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#2--reset-and-clean-the-master-branch)
- [3.  Update master](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#3--update-master)
- [4.  Switch to working branch](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#4--switch-to-working-branch)
- [5.  Merge master to the working branch](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#5--merge-master-to-the-working-branch)
- [C.  Update LFS, merge then push it to remotes](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#c-update-lfs-merge-then-push-it-to-remotes)
- [D.  Update Blender and merge it to the working branch](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#d--update-blender-and-merge-it-to-the-working-branch)
- [E.  Resolve Conflicts, with bias towards Bforartists (HEAD)](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#e--resolve-conflicts-with-bias-towards-bforartists-head)
- [F.  Test  Compile and Debug](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#f--test--compile-and-debug)
- [10.  Commit and Push the merge](https://github.com/Bforartists/Bforartists/wiki/Maintenance:-Merging-Blender-into-Bforartists#10--commit-and-push-the-merge)

*A rough representation of how the remotes and merge branch work weekly:*
![ONENOTE_tAKO5R6DGD](https://github.com/user-attachments/assets/47e48f59-af25-4436-9298-03b27bf01244)

**Note:** This tutorial uses git command line commands, but with a Windows Powershell bias and mention of Meld and Tortoise Git. You may need to "translate" for other platforms and workflows. 


***

# Preliminary Setup

## Chapter 1 - Create Backup clones of both Blender and Bforartists

 ###  1. Clone and download the Bforartists Repository
 
####  **1.1.  Set a folder to store your copy of the Blender source code.**

This guide will assume your chosen folder is `C:\[Working Folder]\`

#### **1.2.  Download the Bforartists source code to a folder called Bforartists:**

    `cd C:\[Working Folder]\`
    `Git clone` [https://github.com/Bforartists/Bforartists.git](https://github.com/Bforartists/Bforartists.git)

#### **1.3.  Update the Bforartists libraries**

Downloads a safe local backup of the Blender repository to make sure you can compile before you try to merge it into your system. It's a safe practice.

`cd "cd C:\[Repository Path]\Bforartists"`

`.\make update`

Alternatively, sometimes the submodules checkout to a headless branch, so checkout the main branch of the submodules and pull.

`git submodule foreach --recursive git checkout main`

`git submodule foreach git pull --rebase origin main`

Get latest branches and download the timeline

`git fetch --all`

`git pull --rebase`

#### **1.4.  Get all the LFS files**

In general this is done through the `make update`, but has been known to fail on earlier versions of Blender.

`git lfs checkout`

`git lfs fetch --all`

#### **1.5.  Compile to test**

`make debug`

`make release`

Or do  a lite compile (disables most dependencies and gets mostly GUI going)

`make lite`

Then open, hopefully nothing was wrong. If opening, you succeeded!

### 2.  Clone and download the Blender Repository

#### **2.1.  Set a folder to store your copy of the Blender source code.**

This guide will assume your chosen folder is `C:\[Repository Path]\`

#### **2.2.  Download the Blender source code to a folder called Blender:**

`cd C:\[Repository Path]\`

`git clone` [https://projects.blender.org/blender/blender.git](https://projects.blender.org/blender/blender.git)`

#### **2.3.  Download the Blender libraries**

`cd C:\[Repository Path]\Blender`

`.\make update`

Make Update will automatically detect the libraries you need and offer to download them for you. Do note this set of libraries is several gigabytes large and may take a while to download.

Get latest branches and download:

`git fetch --all`

`git pull --rebase`

#### **2.4.  Get all the LFS files**

In general this is done through a `make udpate`, but has been known to fail on earlier versions of Bforartists.

`git lfs checkout`

`git lfs fetch --all`

#### **2.5.  Compile to test**

`make debug`

`make release`

Or do  a lite compile (disables most dependencies and gets mostly GUI going)

`make lite`

# Chapter 2 - Prepare the working branch: sync_blender_main with both remotes`

#### **1.  Download another Bforartists clone (or your repository) to a folder called "sync_blender_main"**

*This clone is where you do your merge work, it's another copy of the repository, but the addition is you can pull both Blender repo and your Origin repo to merge both remotes directly to the same "folder". This also helps contain the merge work without altering a working clone of both Blender and Bforartists - meaning you can always "revert" from the backups in case of an emergency (which happens).*

Download the Bforartists source code to a folder called sync_blender_main:

`git clone` [https://github.com/Bforartists/Bforartists.git](https://github.com/Bforartists/Bforartists.git)

Get Bforartists branches:

`git fetch origin`

Now checkout the branch to have it stored locally to checkout to easily.

`git checkout -b master remotes/origin/master`

#### **2.  Add the Blender remote repository to "sync_blender_master"**

*Now let's add blender to this repository, so you now have both Blender and the Bforartists origin.*

Make sure Blender is also added as a remote

`cd "C:\[Repository Path]\sync_blender_main"`

Add the  Blender remote with https.

`git remote add blender` [https://projects.blender.org/blender/blender.git](https://projects.blender.org/blender/blender.git)

**Note:** If you do have an SSH key from Blender and/or want to merge from your branch of Blender, and do plan to commit to Blender directly also, you could need these remote instructions: [https://devtalk.blender.org/t/blender-projects-is-moving-its-git-ssh-domain-to-git-blender-org/41098](https://devtalk.blender.org/t/blender-projects-is-moving-its-git-ssh-domain-to-git-blender-org/41098)`

#### 3. Force Checkout the Blender main branch to have it local (for LFS)
Now checkout the main branch to have it stored locally to checkout to easily - ⚠️ **IMPORTANT** this may error (due to LFS missing, which we haven't downloaded yet), so strong arm it it.

`git checkout -b main remotes/blender/main --force`

**Tip:** TortoiseGit (Windows) give you a gui to do this easily with the checkout command. Search for the remote branch, and then it will do it for you.

Now get all Blender branches and checkout the main:

`git fetch blender`


#### 4. "Make Update" of both remotes to get libraries and LFS files
Ideally, this would have been what you would have done previously. But now this may error. 

Make sure you are in the blender main

`git status`

If not switch to it. If it can't checkout to main, skip to **step 4** and troubleshoot LFS.  

`git checkout main`

Then make the update, this will ask to download the libraries. Say yes. 

`./make update`

Press Y to confirm.

Wait a moment, then do the same for the Bforartists origin master

`git checkout master`

`./make update`

Press Y to confirm, if prompted

**Note:** *This may take a while.*

If you have no issues, you will be able to start the merge at **Step 6
**, start clean and compile. 

**Tip:** Hard reset and clean may help if LFS was having issues when downloading the overlap from both remotes. 

`git reset --hard`

`git clean -fd`


#### **⚠️ 4.  If make Update fails, get all the LFS files to the repo manually to be able to work**

If make update fails (usually due to missing pointers from Bforartists on the Blender LFS remote or missing files on the Bforartists LFS remote), follow these steps and manually checkout and force download LFS - which may help smoothen the ride. 

Fetch all LFS files from all remotes. This will fetch what's available from Blender and Bforartists.

If you fetch all LFS remotes, it might say things are missing, but worth a try. This is due to LFS not populating to older branches.`

`git lfs fetch --all`

Alternatively, fetch from individual remotes.

`git lfs fetch blender`

`git lfs fetch origin`

Then checkout the LFS files from both the origin and blender remotes

`git lfs checkout blender`

`git lfs checkout origin`

**Note:** *This may take a while.*

#### **⚠️ 5.  If LFS is failing due to remote confusion, download the LFS files for Blender/Bforartists with --skip-smudge**

From tests, the dual remote may complain of missing LFS files, so let's momentarily skip smudge conflict issues and pull from Blender and/or Bforartists again.

Install the ability to skip conflicts. 

`git lfs install --skip-smudge`

Then download the LFS again.

`git lfs pull blender`
`git lfs pull origin`

Now revert the --skip-smudge and get LFS back to normal.

`git lfs install --force`

#### **6.  Check if LFS is all fine**

This will do a general check, if it says it's ok, move on.

`git lfs fsck`

If you want to see the pointers and files of the new LFS library, run this:

`git lfs ls-files`

Another manual check is seeing if the splashscreen is Bforartists under `/release/datafiles`

#### **7.  Pull and Update Origin Master**

`git checkout master`

**Note:** A ***Make Update*** will pull, pull submodules, and pull LFS and download library and dependencies, all in one command. If this was done earlier, skip and make sure your submodules are set and clean to main. 

`.\make update`

If `.\make update` wasn't done earlier, this will ask to confirm downloading everything, press Y and continue (wait).

**Tip:** Sometimes compiling break mostly due to dirty submodules that like to get confused. A hard reset of the submodules can be useful for routine merges:

`git submodule foreach --recursive git reset --hard`

`git submodule foreach --recursive git clean -fd`

`git submodule foreach --recursive git checkout main`

`git submodule foreach git pull --rebase origin main`


#### **8.  Pull and Update Blender Main**

`git checkout main`

Now be up to date:

`.\make update`

If `.\make update` wasn't done earlier, this will ask to confirm downloading everything, press Y and continue (wait). But since we did it with the Blender remote, it might not be as intense. 

**Tip:** Sometimes compiling break, mostly due to dirty submodules that like to get confused. A hard reset of the submodules can be useful for routine merges:

`git submodule foreach --recursive git reset --hard`

`git submodule foreach --recursive git clean -fd`

`git submodule foreach --recursive git checkout main`

`git submodule foreach git pull --rebase origin main`


#### **9.  Delete the build solutions from Chapter 1 - to  build from the "sync_blender_master" respository**
*This will help debug the sync builds, as a dirty repository or build may not update dependencies, and if you have build solutions from the backup clones, the Cmake will fail.*



#### **10.  Compile and test**
Checkout to the two remote trunks to test compile:

`git checkout main` / `git checkout master`

Compile each to test:

`./make debug` *(sufficiently fast and feature complete for testing)*

`./make release` *(long, GPU reliant, don't bother but helps)*

Or do  a lite compile (disables most dependencies and gets mostly GUI going):

`./make lite` *(very fast)*

If the compile completed, and the build launches in the /bin/ folder, then you're ready to rumble! 


***

# Chapter 3 - Routine Merge
## A.  Backup Clones for history comparison snapshots
 **1. Copy the Bforartists clone for a backup of the backup**

This makes sure that if you make changes in your original repository or yout working branch clone repository, things won't break. This may take up to 15gigs of space. 

**2. Copy the Blender clone for a backup of your last merge**

This is to keep track of the last time you pulled or did a merge, so you have a snapshot from the past. This may take up to another 15gigs of space. 

**3. Fetch Pull in the original Blender Clone for the latest from Blender**

Now this will give you a snapshot of the day and hour you do the active merge to be able to compare with the copy of the Blender clone from a previous date (ideally a week ago), this helps see comparitive changes without searching the commit logs. 
Comparing the original Blender repository and the Blender Copy repository from a week ago will be referenced as a "Snapshot comparison"

## B.  Start clean and merge the Master into the working branch

### **1.  Fetch latest changes from both remotes…**
Assuming you have the origin (Bforartists) remote and the Blender remote, fetch from all origin.

`git fetch --all`

Or alternatively work with remotes in a sectorized way

`git fetch origin`

`git fetch blender`

### **2.  Reset and clean the master branch.**
Switch to the origin main trunk branch:

`git checkout master`

Hard reset and clean

`git reset --hard`

`git clean -fd`

Check if all is well.

`git status`

### **3.  Update master**

This will then switch the branch to the origin master, cleanes and pulls the submodules from the right branch and updates everything related, then rebase pulls for the history notes to merge them in later. If the lib folder is out of sync and dirty, it may cause issues.

This assumes you have a local branch from the `remotes/origin/master`

If you are not in the master branch, switch to it.

`git checkout master`

Cleanup the lib folder, make sure you pulled the latest from main.

`git submodule foreach --recursive git checkout main`

`git submodule foreach --recursive git reset --hard`

`git submodule foreach --recursive git clean -fd`

`git submodule foreach git pull --rebase origin main`

Update, then pull rebase.

`.\make update`

Now pull with --rebase, this will make sure the Bforartists commit log timeline is linear and flat and stored with the merge.

`git pull origin master --rebase`

### **4.  Switch to working branch**

We are going to use one called sync_blender_main, or any new branch made from the master.

`git checkout sync_blender_main`

Alternatively, checkout the master, then make a new branch called "`merge-week##`"

### **5.  Merge master to the working branch.**

Now merge. 

`git merge master`

Then solve any merge conflicts, though there should not be a case.

## **C. Update LFS, merge then push it to remotes**

### **6.1.  Fetch and Checkout all LFS files from origin (Bforartists remote) and blender (Blender remote)**

*To get the LFS merged from Blender, we will need to download from Blender then update these files with Bforartists changes, then push the combination to the origin remotes. You have to be careful as as this may overwrite Bforartists LFS files or Bforartists may request missing files that Blender LFS may have after a merge - **blocking push rights** - so you must overwrite Blender files with Bforartists files after fetching and checking out the Blender ones first. Any new files will then need to be added to the the Bforartists remote with the Blender files overwritten with the Bforartists changes.* 

**Note:** a `make update` may pull all the LFS files from the origin and blender remotes respectively, naturally, but a `git push` will not push to the LFS origin remote and cause moaning, thus stops you from pushing to the origin remote entirely. These steps makes sure all LFS files are syncing from both remotes with a manual checkout, pull and merge - with a manual push to the origin remote with a Bforartists bias to update freely. 

#### **6.2 Overview with an Example:**
- **Switch to Blender** = Bforartists LFS files disappear and revert to Blender versions when you rebase pull and make update from the Blender remote.  
- **Blender LFS Update** = `splashscreen.png` + `new_icon.svg` is pulled from the Blender remote, new files are now local, but not on the Bforartists remote.
- **Switch to Bforartists** = Bforartists now has the remote origin versions of files, but no `new_icon.svg`, thus there will be a missing pointer failure in the Bforartists remote origin if you try to push to it again. You need to "merge" both LFS remote files with a Bforartists bias. 
- **Get the Blender LFS into Bforartists** = re-download LFS Blender files to the Bforartists branch locally, `splashscreen.png` overwrites with Blender LFS and `new_icon.svg` is added to the branch, ready to go to the remote origin, but they will be the Blender versions of files. 
- **Revert the Bforartists LFS files** = revert the Bforartists LFS versions of files, while retaining new Blender LFS files by pulling from the remote origin again. This overwrites Blender files Bforartists have already changed. 
- **Add new files and push to Bforartists** = commit what's new then push the Bforartists `splashscreen.png` version + `new_icon.svg` to the remote LFS origin again.
- **Now you can commit and push to the remote for a merge without a problem!** 

#### 6.3 - If you haven't already, make sure you have checkout out both LFS remotes, with Blender first, then Bforartists.

`git lfs checkout blender`

`git lfs checkout origin`

**Note:** Take note, this will take some time per batch to checkout.

Then make sure they are up to date

`git lfs fetch --all blender`

`git lfs fetch --all origin`

**Note:** If there are warnings from a Blender bias, that's ok, we added files.

#### 6.4 - Then download LFS. 
These may already be downloaded when you make update per branch, but this is a force manual download of LFS

`git lfs pull blender`

`git lfs pull origin`

#### 6.5 - **(optional) Biased LFS Checkouts with Powershell:**
If you want a biased checkout, and you are on Windows with Powershell, you can run these commands to assist on making sure you're pulling the right files and biases.

```
# Checkout *.SVG files with bias for Bforartists
``$svgFiles = (git ls-files -z "*.svg") -split "`0" | Where-Object { $_ -ne "" }``
`foreach ($file in $svgFiles) {`
`Write-Host "Checking out origin(Bforartists) version for '$file'"`
`git checkout origin/master -- "$file"`
`git add "$file"`
`}`

# Checkout *.BLEND files with bias for Blender
``$blendFiles = (git ls-files -z "*.blend") -split "`0" | Where-Object { $_ -ne "" }``
`foreach ($file in $blendFiles) {`
`Write-Host "Checking out Blender version for '$file'"`
`git checkout blender/main -- "$file"`
`git add "$file"`
`}`

# Define relative paths of Blend files we want to keep from origin (Bforartists)
`$blendFolders = @(`
`"scripts/startup/bl_app_templates_system/",`
`"release/datafiles/",`
`"assets/icons/",`
`"scripts/addons_core/bfa_default_addons/Default_Addons/minilightlib/lightlib/",`
`"tools/utils/"`
`)`

# Iterate through each folder and process .blend files to restore to origin (Bforartists)
`foreach ($folder in $blendFolders) {`
`Write-Host "Processing folder: $folder"`

`# Get all .blend files in the folder using relative paths`
``$blendFiles = (git ls-files -z "$folder*.blend") -split "`0" | Where-Object { $_ -ne "" }``
`foreach ($file in $blendFiles) {`
`Write-Host "Checking out Origin/master version for '$file'"`
`git checkout origin/master -- "$file"`
`git add "$file"`
`}`
`}`

# Checkout *.PNG files with bias for Bforartists
``$svgFiles = (git ls-files -z "*.png") -split "`0" | Where-Object { $_ -ne "" }``
`foreach ($file in $pngFiles) {`
`Write-Host "Checking out origin(Bforartists) version for '$file'"`
`git checkout origin/master -- "$file"`
`git add "$file"`
`}`
```

#### 6.6 - **(optional) How to add an untracked LFS file (larger than 50mb):**
Optional: This is for troubleshooting LFS (adding a new file) when they are missing from the cached trackers, but exist locally (like you added an untracked file)

1.  Track the file with LFS

`git lfs track "[/pathtofile/filename.extension]"`

2.  If it's not detected by LFS from the .gitattributes file, then add that file to the git attributes

`git add .gitattributes release/datafiles/filename.extension`

3.  Commit the file

`git commit -m "Track filename.extensionwith Git LFS"`

#### **6.7  Check if LFS is all fine**
This will do a general check, if it says it's ok, move on.

`git lfs fsck`

If you want to see the pointers and files of the new LFS library, run this:

`git lfs ls-files`

#### **6.8  Now add the pending new files LFS from blender to the origin**
This will globally add all new files, typically pulled by the `make udpate` or `git lfs pull` commands. 

`git add .`

#### **6.4.  Push the LFS changes to the remote origin relevant branches**
First push LFS to branch to make sure all is ok in that branch:

`git lfs push --all origin sync_blender_main`

If that has succeeded, now populate the remote origin master repository with the LFS:

`git lfs push --all origin master`

## D.  Update Blender and merge it to the working branch

###  7.1 Now repeat the process we did with the Master but with the Blender main branch from our second "blender" remote.

This assumes you have a local branch named "main" from the `remotes/blender/main`

`git checkout main`

Hard reset sub-modules and clean them up (optional):

`git submodule foreach --recursive git checkout main`

`git submodule foreach --recursive git reset --hard`

`git submodule foreach --recursive git clean -fd`

`git submodule foreach git pull --rebase origin main`

Download:

`.\make update`

`git pull blender main --rebase`

#### 7.2.  Switch to working branch to get ready to merge

`git checkout sync_blender_main`

#### 7.3.  Merge origin main into the working branch.
This will moan of conflict issues. Don't fret. 

`git merge main`

**Tip:** Use Tortoise Git to see a list of conflicts, or use VSCode to see conflict to then have a short-hand access of files to resolve.

## E.  Resolve Conflicts, with bias towards Bforartists (HEAD)

### **8.1 About resolving conflicts: there will merge conflict warnings. That's ok. Now resolve the conflicts manually.**
How you do this is up to you, but Meld for Windows is good, and Tortoise git hooked to Meld is also fine. There are other solutions with VIM, VSCode, etc - but a 3 column view usually is the easiest user experience to compare and resolve (left HEAD, middle combined, and right INCOMING). 

After resolving a conflict in a file, mark it as resolved, and move on. 

#### **8.2 Shorthand Conflict Resolutions:**

Some documents have a bias and any conflicts can be quickly resolved without the need of conflict resolution.

**HEAD**
`/release/datafiles/icons_svg/`

**MERGE_HEAD (Incoming from Blender)**
`/tests/`
`/tools/`

 Most conflicts will happen with code that has a comment of work we've done.
```
# BFA
#bfa
"bforartists"
/*bfa*/
/* BFA */
// bfa
//bfa
```
#### **8.2 Conflict Resolution Tips:**
 1. When resolving a conflict, it is good to comb each conflicting line and manually resolve, as more often than not it could be syntax changes, api changes, or entire line/s re-ordering and changes. This requires contextual human resolution with bias to preserve the changes we have done while integrating what's new from Blender.   
 2. Most documents can be merged with bias from Bforartists if interface related, but be careful of interface architecture code with some properties/operators defined in C++. These become delicate when Blender does a refactor. 
 3.   Operator and Modifier documents also are important to make sure they are comparable but biased towards Bforartists.
 4.   The rest (core arquitecture) can have a Blender bias and most often won't conflict, but be careful to review if there is.

#### **8.3  Concerning `space_3dview.py` conflicts**
This document has the most amount of changes, so a comparable merge is almost always faulty. To solve this conflict is often easier to manually splice in changes. 

1. Compare current Blender file with last weeks Blender file (use Meld with the backup clones of Blender you previously did) with a "Snapshot comparison"
2. Take note of changes
3. Revert conflicted documents to HEAD (Bforartists)
4. Splice the changes into the Bforartists file manually
5. Create tracker task for anything new to update or document
6. (Optional) Find relevant commit log for the new task

#### **8.4 Concerning themes `user_default_theme.c`:**
Don't merge incoming changes, but regenerate this file from the Bforartists theme file. If the build can't compile due to theme issues, squash and revert this file to Blender (INCOMING), then rebuild the theme from the `Bforartists.xml` after compiling. 

**Note:** *It is now common that Blender breaks theme code as they are trying to minimize it now.*

#### **8.5 Other documents to keep in mind for the Snapshot comparison between Blender backups (if necessary):**
-   space_squencer.py
-   space_time.py
-   space_dopesheet.py
-   space_graph.py

#### **8.6 Concerning new nodes in the `rna_nodetree.cc`**
This one is a little tricky as the documents can't compare and merge easily, so it will always conflict - this is due to adding icons to node headers in the node list to the footer. In this case it is imperative that you do a snapshot comparison with blender to the blender copy from a week ago, and splice in any changes - or refer to the Blender commit logs for new nodes.

#### **8.7.  Additionally double check these:**
 - 3D Sequencer code and scene updating
 - Buildfiles paths and Bforartists versioning
 - Icon list (`UI_icons.hh` & `/source/blender/datafiles/CMakeLists`)
 - Preserving tooltip changes where relevant (they are changed everywhere)
 - Float C++ properties left in properties, modifiers and last operator panels
 - Preserve changes in `versioning_userdef.cc` with clean memory handling for custom operators properties
 - Goo engine code that also affects line width in GPU drawing code
 - Menu order and consistency in python interface files
 - Collapsed disabled properties and sub-panels in interface files (may not comparable in a merge, so guide by using the "prop" values python code)

#### **8.8  Now merge changes from submodules into the `/scripts/addons_core` folder and compare addons**
Preserve Bforartists changes to included core addons or extensions updates:
 -  This is necessary to preserver changes we did to addons, and to make sure these addons are up to date
 -  With Meld, load up one folder from addon `/source/` folder under `/scripts/addons_contrib`, and the addon equivalent in `/scripts/addons_core` then compare code. 

## F.  Test  Compile and Debug

### **9.1.  Do a Debug compilation**
This will help find issues with typos and Cmake, and C++ issues. How you solve these usually happens by comparing documents to the Blender backup (pulled at the same time) with Meld, or by following the rabbit hole of the compile warning or error. It usually is explicit, or with enough clues.

**Note:** *Be careful of a chain of issues which may be solved if you keep things clean and in sync in the build_files.*

**Tip:** For faster "multi-threaded" compilations (doesn't block the machine while compiling), install [Ninja](https://ninja-build.org/) and `make ninja debug`

 1. Download and extract to system
 2. Set the PATH to ninja
 3. Reboot system

#### **9.2.  Debug Compilation issues**
Follow the cookie crumb issues of the compilation process, either from the terminal warnings or launch warnings. Most errors in the build process are evident to what is wrong, in most cases. Other times it might be a chained issue. This is a whack-a-mole time 

**Tip:** *If things are too broken, revert the trouble file and/or re-compare to the Blender backup files if things get messy - or start the merge again by aborting the merge, resetting the repository, cleaning things up, and repeating the process.* 

#### **9.3.  Do a full Release compilation (optional)**
This is to test GPU issues, like hip, optix or cuda. This compilation can take up to 1.5 hours with full arquitecture for Cycles, alternatively a `make full` will get you most of the way there to test things if necessary. 

#### **9.4.  After compiling successfully, open and test GUI**
This is to test if the software loads and doesn't crash. If it crashes, something with how it was compiled needs debugging. Sometimes the crash logs will help. 

#### **9.5.  Debug GUI**
If it loads but doesn't crash - but the interface is broken, or eventually crashes, these are due to mostly typos in the interface code that cause issues, or more serious issues by missing properties/operators or legacy operators/properties that survived a merge in the interface python files. 

### 10.  Commit and Push the merge
Once you have debugged the build and managed to launch and use the interface...

Congratulations, you have successfully done a merge! Now you will be ready to push to the remote.

#### **10.1  Push your commits with the merge and resolutions and biased resolution of LFS**
Provided you merged and pushed the LFS files with a Bforartists bias to the origin remote, you will be able to push. 

`git push origin sync_blender_main`

#### **10.2 -  Pull the merge branch to `master` on Github**
Best done online using the github tools, to trigger actions and compilations. 

#### **10.3 -  Wait for the Actions to compile**
This will test on Macos and Linux and Windows with a simple `make` command (no GPU dependencies). If you don't have those operating system, you may find a debugging issue to solve after this step. 

If one of them fail, the build script on github should show the error and can be retriggered after committing and pushing the fix. 

 #### **10.4 -  Merge Pull request and done!**
After successful compilations on the Github actions, and local compilations, and tests - the merge is done and can be pulled and merged into the master branch. 

Celebration time! The fork survives yet another day. 🎉Thank you for keeping Bforartists alive and well! 💙
