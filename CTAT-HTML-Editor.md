## Table of Contents
1. [Introduction](#introduction)
2. [Overview of the editor tools](#overview-of-the-editor-tools)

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

* File
  * New Package 
  * New File
  * Open File
  * Save
  * Save As...
  * Download Package
* Edit
  * Copy
  * Paste
  * Undo
  * Redo
  * Delete selection
  * Disable Snap-to-grid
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

### Component palette
The Components palette has three sections:
1. **CTAT Composite**: These are components made up of more than one CTAT standard components. For example, the **Hint Widget** is a single component made up of a [[CTATHintWindow]], [[CTATHintButton]], and [[CTATDoneButton]] and is provided for convenience.
1. **CTAT Standard**: These are the standard CTAT components that support tutoring.
1. **HTML**: These are generic HTML components that provide no support for tutoring. They can be useful for setting the layout or look of the interface. For example, you might use an HTML Image component to display a logo on your tutor interfaces. 

### Properties Panel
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
