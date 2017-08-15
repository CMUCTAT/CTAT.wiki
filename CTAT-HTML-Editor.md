## Table of Contents
1. [Introduction](#introduction)
2. [Overview of the editor tools](#overview-of-the-editor-tools)
   1. [Background](#background)
   1. [Menus](#menus)
   1. [Tool bar](#tool-bar)
   1. [Component palette](#component-palette)
   1. [Properties panel](#properties-panel)
   1. [Status bar](#status-bar)

## Introduction
The CTAT HTML Editor is a web-based tool that supports drag-and-drop interface building without coding HTML directly. The editor allows users to quickly build tutor interfaces using CTAT components. 

The editor places all components at fixed locations on the tutor interface. Depending on the complexity of your interface, using the editor output as-is might be sufficient for your needs. If you want more sophisticated HTML features, such as flexible layouts that resize to different screen formats, you might start with a prototype created in the editor, then switch to hand-editing the output .html files.

The editor is hosted on the CTAT CDN web site: [http://cdn.ctat.cs.cmu.edu/html-editor/editor.html](http://cdn.ctat.cs.cmu.edu/html-editor/editor.html)

> ![](http://ctat.pact.cs.cmu.edu/images/alert_32.gif) **Important** 
>    
> If you have never used the CTAT HTML Editor, please see the requirements and instructions in [[Quick Start]]. A Google Drive or Dropbox account is required to use the editor.

## Overview of the editor tools
The main window contains a blank background area in the center (1), a menu bar (2), a tool bar (3), a component palette (4), a properties panel (5), and a status bar (6). 

![HTML Editor](http://ctat.pact.cs.cmu.edu/images/wiki/html-editor-tools-overview.png)

_CTAT HTML Editor tools_

### Background
The background area (sometimes called the _stage_) is a simple container that defines your tutor interface. This is where you should place all of the CTAT and non-CTAT components that make up your tutor. 

You can change the width and height by dragging a side or corner of the background container, or you can set **Width** and **Height** values in the **Position / Size** section of the Properties panel. As with all components that you add to your interface in the editor, the tutor is always displayed using the width and height you specify. You should consider the size and orientation of the devices that you expect your tutor to be used on when setting the width and height.

> ![](http://ctat.pact.cs.cmu.edu/images/tip.gif) **Tip** 
>    
> Some properties of a container are inherited by items in the container. For example, if you want all of the text displayed in you tutors' interface to be the same, you can set the font size, color, and so on, for the Background before adding other components. When you add other components, they will automatically inherit the same font size, color, etc., but you can override the inherited settings for any component as needed.

### Menus
The menu bar includes the typical menu options you would expect to find on an editor.

* File
  * **New Package**: Creates a new set of empty folders with the recommended structure for a new CTAT tutor. Prompts for a name to give to the new package folder. 
  * **New File**: Opens a new blank interface file. If another file is already open and has unsaved changes, you are prompted to save or discard the changes.
  * **Open File**: Opens an existing interface file. _Note: only files with the `.ed.html` extension can be opened in the editor._
  * **Save**: Saves the current interface file, replacing the existing file (if previously saved). 
  * **Save As...**: Saves the current interface file using a new file name.
  * **Download Package**: Downloads an existing package folder and all of its contents as a .zip file.
* Edit
  * Copy
  * Paste
  * Undo
  * Redo
  * Delete selection
  * Disable/Enable Snap-to-grid
  * Bring to front
  * Bring forward
  * Send backwards
  * Send to back
  * Arrange
    * Align left
    * Align center (horizontal)
    * Align right
    * Align top
    * Align center (vertical)
    * Align bottom
    * Distribute horizontal
    * Distribute vertical
* View
  * Launch Interface
  * Show Tab Order
  * Groups
  * Stylesheets
  * Scripts
  * Custom CSS
* Insert
  * Image
  * Container
  * CTAT Component
  * Grouping List
  * Multiple Choice
  * Stylesheet
  * JS Script
* Help
  * CTAT HTML Documentation
  * Report a bug or ask a question

### Tool bar
The tool bar contains icons that you can click as short-cuts for often used functionality.

![Save icon](http://ctat.pact.cs.cmu.edu/images/wiki/save-icon.png) **Save**: Save the interface. Prompts for a package and file name if the interface is new.

![Undo icon](http://ctat.pact.cs.cmu.edu/images/wiki/undo-icon.png) **Undo**: Undo the most recent change to the interface.

![Redo icon](http://ctat.pact.cs.cmu.edu/images/wiki/redo-icon.png) **Redo**: Redo the last change that was undone with **Undo**.

![Delete icon](http://ctat.pact.cs.cmu.edu/images/wiki/delete-icon.png) **Delete**: Delete the selected component(s) from the interface.

![Copy icon](http://ctat.pact.cs.cmu.edu/images/wiki/copy-icon.png) **Copy**: Copy the selected component(s) to the clipboard.

![Paste icon](http://ctat.pact.cs.cmu.edu/images/wiki/paste-icon.png) **Paste**: Paste the last copied component(s) from the clipboard to the interface.

![Front icon](http://ctat.pact.cs.cmu.edu/images/wiki/front-icon.png) **Bring to front**: If one or more components are on top of the selected component, the selected component is moved above of the other components.

![Forward icon](http://ctat.pact.cs.cmu.edu/images/wiki/forward-icon.png) **Bring forward**: If one or more components are on top of the selected component, the selected component is moved above the component immediately on top of it.

![Backward icon](http://ctat.pact.cs.cmu.edu/images/wiki/backward-icon.png) **Send backward**: If one or more components are below of the selected component, the selected component is moved beneath the component immediately below it.

![Back icon](http://ctat.pact.cs.cmu.edu/images/wiki/back-icon.png) **Send to back**: If one or more components are below the selected component, the selected component is moved beneath the other components.

![JS icon](http://ctat.pact.cs.cmu.edu/images/wiki/js-icon.png) **Import JavaScript file**: Import a JavaScript file in the interface.

![CSS icon](http://ctat.pact.cs.cmu.edu/images/wiki/css-icon.png) **Import CSS file**: Import a CSS (Cascading Style Sheet) file in the interface.

![Grid icon](http://ctat.pact.cs.cmu.edu/images/wiki/grid-icon.png) **Enable/Disable snap to grid**: If enabled, components will automatically be moved to the closest grid juncture when added to or moved in the interface. 

![Lasso icon](http://ctat.pact.cs.cmu.edu/images/wiki/lasso-icon.png) **Lasso tool**: When enabled, the mouse pointer changes to allow you to hold down a mouse button and drag to select several components at once. When the mouse button is released, the items are selected, and the lasso tool is disabled until the icon is selected again.

![Launch icon](http://ctat.pact.cs.cmu.edu/images/wiki/launch-icon.png) **Launch interface**: Opens the interface in a new window for connecting to the authoring tools. 

![Help icon](http://ctat.pact.cs.cmu.edu/images/wiki/help-icon.png) **Help**: Opens the CTAT documentation in a new tab or browser window.

### Component palette
The Component palette has three sections:
1. **CTAT Composite**: These are components made up of more than one CTAT standard components. For example, the **Hint Widget** is a single component made up of a [[CTATHintWindow]], [[CTATHintButton]], and [[CTATDoneButton]] and is provided for convenience.
1. **CTAT Standard**: These are the standard CTAT components that support tutoring.
1. **HTML**: These are generic HTML components that provide no support for tutoring. They can be useful for setting the layout or look of the interface. For example, you might use an HTML Image component to display a logo on your tutor interfaces. 

### Properties panel
The Properties panel allows you to set various properties to style your components. The available settings depend on the component that is currently selected. The properties are grouped together in sections:
* **Attributes**
* **Colors / Background**
* **Border**
* **Font**
* **Margins / Padding**
* **Position / Size**

Note the minus sign in the top-right corner of each section. Clicking the minus sign collapses that section. If a section is collapsed, a plus sign is shown instead. Clicking the plus sign expands the section.

### Status bar
The status bar has four sections:
1. System messages
1. Package, folder, and file name of the current interface, e.g., "MyFractionAddition/HTML/fractionAddition".
1. The type of the component currently under the mouse pointer, such as, "CTAT Text Input" or "Background".
1. The x,y coordinates of the mouse pointer on the stage.

## Using the tools
_TBA_

[[Back to top | CTAT HTML Editor]]