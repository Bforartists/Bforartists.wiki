To make a release, we also need to "freeze", compile and upload the documentation for the release. 

## **1. First Fetch and Pull the documentation repository**
You can clone the repository from here:
	https://github.com/Bforartists/Manual
	

## **2. Update version numbers in the Manual**

Relevant Documents:
- 1 Introduction
- 38 Bforartists History
- 39 Manual Update History


## **3. Commit changes to Master**
Commit then push. 

## **4. Create a branch with the version number**
Create new branch from master. 
- Format: `v#.#.#`

## **5. Push to the branch**

## **6. Now in Linux Ubuntu (or Windows) we need to compile the PDF files**

To do this, split into chunks of 200 or so files in sub folders, though maybe you have enough ram to do it all (400+ files). 

After being split into groups, run this script in a terminal launched from in the sub folders:

    lowriter --headless --convert-to pdf *.odt

Wait for the conversion then compare document count to make sure everything converted correctly. 

***Note:** Make sure you have the latest LTS version of Libreoffice installed*. 

### ***ALTERNATIVE WITH WINDOWS:***
In Windows, open Command Prompt (or open Command Prompt in folder)

CD to documents folder

    "C:\Program Files\LibreOffice\program\soffice.exe" --headless --convert-to pdf *.odt

***Note:** Make sure the LO service is not running.* 

Or run this one as an isolated instance:

    "C:\Program Files\LibreOffice\program\soffice.exe" -env:UserInstallation=file:///tmp/LibreOffice_Conversion_${USER} --headless --convert-to pdf *.odt

			

## **7. After compiling the PDF files, you now have to combine them to one file**

Copy the PDF to the convert folder in the Release Repository

Install and Open [PDFSam Basic](https://pdfsam.org/download-pdfsam-basic/)

Load up the "Merge" mode

Then load them all into PDFSam Basic 

Setup the conversion settings in PDFSam Basic
- Interactive Forms (Acro Forms) = *Discard forms*
- Bookmarks handling = *Create one entry for each merged document*
- Table of Contents = *Generate from file names*

Run the conversion

Rename the file

 - Format: `Bforartists3_v###_Reference_Manual`

	

## **8. Create a Release on Github**

Now you can go to the releases page on github, and create a "new release". 

Setup Tag from the branch
- Format: `v#.#.#`

Select the relevant branch 
- Branch: `v#.#.#`

Add copy:
- Title: `Bforartists 3 Reference Manual - Version 3.2.2`
- Body: 

			This is the reference manual for Bforartists 3 version #.#.#. The source code files contains the editable odt files.
			Bforartists is a fork of the popular 3D software Blender. With the goal to improve the UI. It can be found here: 
			https://github.com/Bforartists/Bforartists
Upload PDF to the New Release page

Publish and Release! 

## 9. Rename correctly, compare then upload to Nextcloud
Create folder in the Documents folder of Nextcloud
- Format: `manual bfa 3 pdf's version #.#.#`

Rename all spaces " " to "_"  using a batch renamer (Windows Powertools is useful here)

Copy files to the manual folder on Nextcloud

Upload to Nextcloud `//Documents/manual bfa 3 pdf's version #.#.#`

## 10. Compare them using Merge to see if any file names have changed
Use [Meld](https://meldmerge.org/) to compare folders of previous version (located on Nextcloud)
To do this, load and compare former documentation folder and compare with new folder
Take note of file name changes

## 11. Update links on the Website
Let @Reiner know once you're done. 
If you have access to the website, update the website links from the server file links
Update copy for the right version on the documentation website




