# Using the CTAT HTML Editor

## Requirements
The HTML editor requires cloud storage for saving the tutor interfaces you build. The editor currently supports Google Drive and Dropbox. 

1. Either the [Chrome](https://www.google.com/chrome/) browser or [Firefox](https://www.mozilla.org/en-US/firefox/products/). The editor uses site cookies, so you need to allow them in your browser. For example, to allow cookies in Chrome, go to **Settings** > **Privacy** > **Content Settings...** and uncheck "Block third-party cookies and site data". 
2. An account for [Google Drive](https://drive.google.com) or [Dropbox](https://www.dropbox.com/) access.
3. The Google Drive or Dropbox app for syncing a cloud folder to a local one: [Google Drive](https://g.co/getdrive) or [Dropbox Basic](https://www.dropbox.com/).

Note: While it is not strictly required that you use the Google Drive app or Dropbox app to sync to a local directory on your computer, it makes the workflow much more intuitive by allowing you to save your interfaces (in the editor) and your behavior graphs for those interfaces (in CTAT) to the same directories.

## Installation and Start up
These are steps you only need to do once.

### Install and setup your cloud app
1. Install the Google Drive or Dropbox app; create an account on the cloud site if you do not have one already.
1. Set up the app:
   * In the Google Drive app, create a folder named **CTAT** at the root level of your synced Google Drive folder, or
   * In the Dropbox app, create a folder named **CTAT** in the **Apps** directory of your synced Dropbox folder.
1. Tell the app to sync the **CTAT** folder to the **CTAT** folder on your local drive. Note: It is possible to sync only certain cloud folders to your local machine. See [Change your sync settings](https://support.google.com/drive/answer/2375083?hl=en&ref_topic=6069785) for Google Drive or [Use Selective Sync](https://www.dropbox.com/en/help/4456) for Dropbox.

### Install and set up the Authoring Tools
1. Install CTAT by downloading and running the installer appropriate for your machine. When prompted to select a _CTAT Workspace_, choose the synced **CTAT** folder. Or, if you've already installed CTAT, you can change the CTAT Workspace by selecting **Tools** > **CTAT Preferences** from the Authoring Tools menu. (Note that it is not _required_ that you set your workspace to the synced **CTAT** folder, but most users find it useful.)

### Set up the HTML editor
1. In your browser, open the [CTAT HTML editor](http://cdn.ctat.cs.cmu.edu/html-editor/editor.html). 
1. In the editor web page, choose Google Drive or Dropbox, and login. 
1. Create a _package_ for your tutor by choosing **File** > **New Package** from the menu. At the prompt, enter a meaningful name for your package, e.g. "FractionAddition". A _package_ is a folder with a specific layout that will hold all of the HTML files, behavior graph files, and other assets (such as images) for one or more tutors. The package folder will be created as a sub-folder of your **CTAT** folder.

## Creating your First Tutor

## Adding Files, Features and More Tutors to your Package

## Exporting and Deploying your Package