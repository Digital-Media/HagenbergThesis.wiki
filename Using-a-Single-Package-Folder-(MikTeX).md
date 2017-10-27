If the **HagenbergThesis** LaTeX package is used for _multiple_ documents in different folders, it is cumbersome to keep them consistent and synchronized with the current repository version. This page describes how to **avoid multiple copies** of the Hagenberg style/class files by installing a **single set** of these files in a central location on your machine. 

**Note** that the following instructions apply to **MikTeX** and **Windows** only, but it should be straightforward to set this up in other LaTeX/OS environments. Also, if you are working on a single document only, you should not bother about this setup at all.

**Prerequisites:** MikTeX and GIT must be installed.

### Instructions:
1. Create a new folder, e.g., `c:\localtexmf\tex\latex\`.

2. Inside this folder, clone the HagenbergThesis git repository to a new folder `hagenberg`
(e.g., using _GitBash_):

 	`git clone --branch master --depth 1 https://github.com/Digital-Media/HagenbergThesis.git hagenberg`

3. In folder `hagenberg`: manually **delete** everything **except** the files

	`.git`, `*.cls`, `*.sty`

4. Commit these changes locally (**do not push**):

	`git commit`
	
	**NOTE:** Never push this repo!

5. Notify MikTeX about the new package location by running 

	MikTeX &rarr; Maintenance (Admin) &rarr; MikTeX Settings (Admin) &rarr; Roots &rarr; Add.. `C:\localtexmf`

In your local document folders, you can now delete all `*.cls`, `*.sty` files that are part of the
HagenbergThesis package. From now on, LaTeX will search for the required class and style files in the `localtexmf`
folder.

### Updating the local repo:

Whenever appropriate, you may update the local installation to the current release
by performing these steps:

1. To update (without restoring the deleted files) simply enter `c:\localtexmf\tex\latex\hagenberg` and do:

	* `git fetch --depth=1`

	* `git merge`

2. Run MikTeX &rarr; Maintenance (Admin) &rarr; MikTeX Settings (Admin) &rarr; General  &rarr; **Refresh FNDB**

That's it. No package sync/update trouble no more!

### Update: 

This approach should be **obsolete** soon, since the Hagenberg bundle is going to be available on CTAN.
