## Table of Contents
1. [Introduction](#introduction)
2. [Overview of the editor tools](#overview-of-the-editor-tools)
   1. [Background](#background)
   1. [Menus](#menus)
   1. [Tool bar](#tool-bar)
   1. [Component palette](#component-palette)
   1. [Properties panel](#properties-panel)
   1. [Status bar](#status-bar)
3. [Using the tools](#using-the-tools)
   1. [Create a Grouping List](#create-a-grouping-list)
   1. [Create a Multiple Choice question](#create-a-multiple-choice-question)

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
  * For **Copy**, **Paste**, **Undo**, **Redo**, **Delete selection**, **Enable/Disable Snap to grid**, **Bring to front**, **Bring forward**, **Send backwards**, and **Send to back** menu items see [Tool bar](#tool-bar).
  * Arrange: Align two or more selected components or distribute three or more selected components. 
    * **Align left**
    * **Align center (horizontal)**
    * **Align right**
    * **Align top**
    * **Align center (vertical)**
    * **Align bottom**
    * **Distribute horizontal**
    * **Distribute vertical**
* View
  * **Launch interface**: Opens the interface in a new window for connecting to the authoring tools.
  * **Show/Hide Tab Order**: Temporarily show the tab-order number next to all components on the stage.
  * **Groups**: Shows any component groups created with **Grouping List**. If any such group is defined in the interface, the group name is listed in a sub menu; mousing over the listed name highlights the components in that group, and clicking the listed name opens the group editor.
  * **Stylesheets**: Shows any external CSS files that have been inserted (with the **Insert > Stylesheet** menu, for example). If any CSS files have been inserted, the file name is listed in a sub-menu, and clicking the file name removes the .css file from the interface.
  * **Scripts**: Shows any external JavaScript files that have been inserted (with the **Insert > JS Script** menu, for example). If any JavaScript files have been inserted, the file name is listed in a sub-menu, and clicking the file name removes the .js file from the interface. 
  * **Custom CSS**: Opens the **Edit CSS Rules** dialog. The dialog allows you to add or edit styles saved directly in the .html file.
* Insert
  * **Image**: Opens the **Choose Image** dialog, allowing you to insert an image in your interface. This is a generic HTML component that is not tutor-able. 
  * **Container**: Inserts a container (that is, a `<div>` element) that can be useful for setting the layout or look of the interface. This is a generic HTML component that is not tutor-able.
  * **CTAT Component**: Inserts a standard CTAT components in your interface when you click on one of the sub-menu items.
  * **Grouping List**: Opens the **New Group** dialog, allowing you to specify a list of CTAT components for inclusion in a group. Any CTAT components that are selected before opening the **New Group** dialog are automatically add to the list. (See [[CTATGroupingComponent]] for more information.)
  * **Multiple Choice**: Opens the **New Question** dialog, which allows you to create a group of CTAT radio buttons or a group of CTAT check boxes.
  * **Stylesheet**: Inserts a reference to an external CSS stylesheet file. 
  * **JS Script**: Inserts a reference to an external JavaScript file.
* Help
  *  **CTAT HTML Documentation**: Opens the CTAT documentation in a separate browser tab.
  *  **Report a bug or ask a question**: Opens the CTAT users' forum in Google Groups.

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
The Component palette contains a list of all of the components that can be added to your interface in the editor. The palette has three sections:
1. **CTAT Composite**: These are components made up of more than one CTAT standard components. For example, the **Hint Widget** is a single component made up of a [[CTATHintWindow]], [[CTATHintButton]], and [[CTATDoneButton]] and is provided for convenience.
1. **CTAT Standard**: These are the standard CTAT components that support tutoring.
1. **HTML**: These are generic HTML components that provide no support for tutoring. They can be useful for setting the layout or look of the interface. For example, you might use an HTML Image component to display a logo on your tutor interfaces. 

Clicking on a component in the palette causes a new component to be dragged. Move the mouse pointer to the stage and click again to drop the component. For two of the composite components (**Grouping List** and **Multiple Choice**), clicking on the name in the palette opens a dialog window, allowing you to set initial parameters required for the component before it is added to the stage.

> **Note**
>
> Other HTML components can be added to your interface _outside the editor_, for example, by editing the generated _interfaceName_.html file in a text editor. Keep in mind that, if you modify your HTML interface outside the editor, you will not be able to see those changes in the editor, and that changes to the interface made in the editor will overwrite any changes made outside the editor. 

### Properties panel
The Properties panel allows you to set various properties to define and style your components. The available settings depend on the component that is currently selected. Not all settings are appropriate for every component. 

The properties are grouped together in sections:
* **Attributes**: This section is where you specify the name (the `id` attribute) of the component and—for CTAT components—any settings that initialize the component and control tutoring.
* **Colors / Background**: This section is where you specify the foreground and background color (or image) of the component. For text-based components, the _foreground_ refers to the color of the text.
* **Border**: This section is where you specify the border of the component.
* **Font**: This section is where you specify the font of the component's text.
* **Margins / Padding**: This section is where you specify the margins and padding to control the space around the component.
* **Position / Size**: This section is where you specify the position and the width and height of the component.

Note the minus sign in the top-right corner of each section. Clicking the minus sign collapses that section. If a section is collapsed, a plus sign is shown instead. Clicking the plus sign expands the section.

### Status bar
The status bar beneath the stage area provides useful information as you work on your interface. It is divided into the following four sections from left to right:
1. System messages, such as notifications when a package is created or files are loaded.
1. The package, folder, and file name of the current interface, e.g., "MyFractionAddition/HTML/fractionAddition".
1. The type of the component currently under the mouse pointer, such as, "CTAT Text Input" or "Background".
1. The x,y coordinates of the mouse pointer on the stage, relative to the background.

## Using the tools

### Create a Grouping List
Interface components can be grouped together so that they function as a unit. This is especially useful when you want to hide or show some interface components based on actions taken by students in your tutor. You can create a group of components in two ways: by putting components in a Grouping Container, or by creating a list of components to be grouped. Using a **[[Grouping Container|CTATGroupingComponent]]** to create a physical group makes sense when the components are near each other. When they are not near each other (or anytime you prefer not to use a container), you can use the Grouping List dialog to define a logical group.

To define a **Grouping List**, 
1. Click to select all of the components you want to add to the group. 
1. Then click on **Grouping List** in the Component palette. This will open a dialog listing all of the components that were selected.
1. Enter a name for the group, e.g., "group2" in the **Group ID** field.
1. Click the **Save Group** button.

![Group List dialog](http://ctat.pact.cs.cmu.edu/images/wiki/group-list-dialog.png)

_Group List dialog_

A Grouping List is not visible in your tutor interface. 
To view, edit, or delete a group:
1. Click on **Groups** in the **View** menu. Names of defined groups are displayed in a submenu.
2. Move the mouse over the group name ("group2") in the submenu that you want to view. The background of the interface components in the group turns green as shown below.
3. Click the group name in the submenu. The **Edit Group** dialog opens.

![Group List view](http://ctat.pact.cs.cmu.edu/images/wiki/group-list-view.png)

_View or edit a Group List_

From the **Edit Group** dialog you can delete components from the group, add other components to the group, or delete the entire group.

> **Note**
>
> Deleting a component from the group or deleting a Grouping List does not delete any of the components in the group. 

### Create a Multiple Choice question
With the editor, you can create a group of components that work together for multiple choice questions. You can create the group by selecting the **Multiple Choice** widget from the Components palette or by adding components manually and configuring them to work together. 

Before creating a multiple-choice question, you should consider the following:
* Should the student be able to select more than one choice? If the answer is "No", use radio buttons. If "Yes", use check boxes.
* Should each selected choice be evaluated as correct or incorrect when the student makes the selection? If the answer is "No", include a **Submit Button**.

Typically, for multiple-choice questions that have only one correct answer, you would use a group of radio buttons without a submit button. For example, if the choices for the question are "Yes", "No", and "Maybe", clicking the correct choice evaluates as correct and disables all of the choices. 

However, for questions that require more than one choice be selected for the correct answer, you would typically use a group of check boxes with a submit button. For example, if the choices for the question are "Una", "Uno", and "Un", and the correct choices are "Una" and "Un", the student can select both choices then submit both at the same time to have their answer evaluated as correct. 
 
#### Using the Multiple Choice widget
The multiple choice widget allows you to configure a group of components using either check boxes or radio buttons. 

_TBA_

#### Creating your own Multiple Choice widget
These are the steps you might take to create a multiple-choice question with more than one correct choice.  

1. Add an HTML Container to your interface. 
   > **Note**: If you set an ID for the container of your components, make sure you do not use the Group Name.
2. Add a Text Field component at the top of the container. This will be the question.
3. Add two or more Check Box components to the container. For each, set the following attributes in the Properties panel: 
   1. Set a unique **ID** for the check box, 
   1. Un-check the **Tutored** attribute,
   1. Set the text for the choice in the **Label** attribute, and 
   1. Set the **Group Name** to be the same for all check boxes (e.g., "cbGroup").

![Multiple choice check box settings](http://ctat.pact.cs.cmu.edu/images/wiki/manual-multi-choice.png)

_Settings for a multiple choice check box_

4. Add a Submit Button component below the check boxes. Set the following attributes in the Properties panel:
   1. Set a unique **ID**, (e.g., "submitCheck"), 
   1. Set the **Label** (e.g., "Submit" or "Check"), and 
   1. Set the **Target ID** to the **Group Name** used for the check boxes.

![Multiple choice submit button settings](http://ctat.pact.cs.cmu.edu/images/wiki/manual-multi-choice-submit.png)

_Settings for a multiple choice Submit button_


[[Back to top | CTAT HTML Editor]]