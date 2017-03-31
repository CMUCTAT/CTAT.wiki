# Using the CTAT HTML Editor

## Requirements
The HTML editor requires cloud storage for saving the tutor interfaces you build. The editor currently supports Google Drive and Dropbox. 

* CTAT 4.2.0 or later.
* Either the [Chrome](https://www.google.com/chrome/) browser or [Firefox](https://www.mozilla.org/en-US/firefox/products/). The editor uses site cookies, so you need to allow them in your browser. For example, to allow cookies in Chrome, go to **Settings** > **Privacy** > **Content Settings...** and uncheck "Block third-party cookies and site data". 
* An account for [Google Drive](https://drive.google.com) or [Dropbox](https://www.dropbox.com/) access.
* The Google Drive or Dropbox app for syncing a cloud folder to a local one: [Google Drive](https://g.co/getdrive) or [Dropbox Basic](https://www.dropbox.com/).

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
1. Install CTAT by downloading and running the installer appropriate for your machine. 
2. When prompted to select a _CTAT Workspace_, choose the synced **CTAT** folder. Or, if you've already installed CTAT, you can change the CTAT Workspace by selecting **Tools** > **CTAT Preferences** from the Authoring Tools menu. (Note that it is not _required_ that you set your workspace to the synced **CTAT** folder, but most users find it helpful.)

### Set up the HTML editor
1. In your browser, open the [CTAT HTML editor](http://cdn.ctat.cs.cmu.edu/html-editor/editor.html) in a new browser tab or window. 
1. In the editor web page, choose Google Drive or Dropbox, and login. 
1. Create a _package_ for your tutor by choosing **File** > **New Package** from the menu. At the prompt, enter a meaningful name for your package, e.g. "FractionAddition". A _package_ is a folder with a specific layout that will hold all of the HTML files, behavior graph files, and other assets (such as images) for one or more tutors. The package folder will be created as a sub-folder of your **CTAT** folder.

## Creating your First Tutor
1. In the HTML editor, create your student interface with at least a CTAT Hint Widget and one other CTAT component. Use the Properties panel on the right to set the component ID to a name ("problemStatement", "givenAddend1", etc.) meaningful for your tutor. **Note**: It is important that you name your components with meaningful names _before_ you create a behavior graph (rather than accepting the default names the editor assigns), as those names will be used in the graph. If you change the names later in the interface, you will have to change them in your behavior graphs, too.
1. In the editor, choose **File** > **Save** to save it to the package you created earlier.
   1. Select your package name from the drop-down list in the **Save to Package** dialog. 
   2. Enter a name for your interface in the **Interface Name** field, and save click OK. 
      * The interface file is saved to the HTML subfolder of the package folder.
        > Note that there are _two_ .html files saved: one with extension _interfaceName_.ed.html and one with extension _interfaceName_.html. The first one contains extra information required by the editor; the second has the extra information removed and is suitable for use outside the editor.
      * A CSS (Cascading Style Sheet) file named _interfaceName_-styles.css is saved to the HTML/Assets folder of your package. This style sheet file contains information about the fonts, borders, and other visual attributes set for the components in your interface.
1. While **CTAT for HTML and Flash** is running with a blank graph tab in focus, choose **View** > **Launch** in the editor. The student interface will appear in its own Student Interface window, and an indicator in the CTAT tab should change from black to green as the interface connects.
1. On the interface in the Student Interface window, enter your problem's given values (fields that should be filled in before the student begins) in the proper CTAT components. For example, if you were creating an interface for fraction addition, you would enter the numerator and denominator of the two fractions to be added for this problem.
1. In CTAT, choose **Graph** > **Create Start State** and name the problem. You should see a start state created in the graph pane, and CTAT's **Author Mode** change to Demonstrate. The "start state" contains the given values for this problem.
1. Demonstrate a solution by entering steps in the interface. You should see your steps recorded in the CTAT graph tab.
1. In CTAT, save your graph to the same package's FinalBRDs subfolder. **Note**: Keep in mind that, in CTAT you should always save .brd files to the FinalBRDs folder, but in the HTML editor you simply specify the package name rather than the HTML folder.

Using the editor, you can edit a student interface file as often as you wish. You'll find your student interfaces with the extension **.ed.html** in your package's HTML subfolder; choose these to edit an existing interface. The editor's **.ed.html** files include extra information the editor needs to enable you to resume editing. Whenever you save, the editor creates an equivalent **.html** suitable for use on the web (or for launching your interface from the CTAT authoring tools). 

Outside the editor, you can edit this .html output itself. But once you change the output .html, you cannot then make those changes visible to the editor. It may be wise to think of the editor as a means to quickly assemble and refine a student interface. If you then want more sophisticated HTML features, such as flexible layouts that resize to different screen formats, then you may want to switch to hand-editing the output .html files.

## Adding Files, Features, and More Tutors to your Package
You can have any number of .html and .brd files in a package and pair them as you wish to create problems.

If your tutors need other files, such as images, CSS stylesheets, or other JavaScript files, use the editor's **Insert** menu to specify where they are. 
   * If you've created new images or other files for your tutor, we recommend that you first save them in your package's HTML/Assets subfolder and insert them from there. 
   * If you load files from another location in cloud storage, then they will be copied to the package's HTML/Assets subfolder. 
   * If you specify a URL, a reference (such as a `<link>` tag) will be added to your HTML file. The file referenced by the URL will _not_ be copied to the package's HTML/Assets subfolder.
   * If you modify a file (such as a CSS stylesheet), you will need to insert it again in the editor file in order to see the changes you've made in the editor.


## Exporting and Deploying your Package

Export your package to a .zip file by choosing **Download Package** from the **File** menu. You can then deploy the package to a Learner Management System (LMS), such as TutorShop.