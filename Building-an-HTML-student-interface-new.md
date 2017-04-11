Building an HTML student interface for fraction addition
========================================================

Table of Contents
-----------------

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Adding CTAT Components](#adding-ctat-components)
4. [Preview your tutor](#preview-your-tutor)
5. [Save your tutor](#save-your-tutor)
6. [Next steps](#next-steps)

Introduction
------------

In this tutorial, you will create a student interface for solving fraction addition problems. You will use the 
CTAT HTML Editor to construct your interface. If you have never used the CTAT HTML Editor, please see the requirements and instructions for [[using the HTML editor|ctat-html-editor]].

The finished interface is shown below. This is one interface design (of many possible designs) for solving fraction 
addition problems. Feel free to follow this one as a template, expand it, or create something completely different.

![](http://ctat.pact.cs.cmu.edu/images/wiki/html-ui_build-finished.png)

_The finished fraction addition interface._

## Getting Started

The first step in building a student interface is to open the [**CTAT HTML Editor**](http://cdn.ctat.cs.cmu.edu/html-editor/editor.html) in a separate tab or browser window.

Once you've launched the editor, create a new package for your interface:

1.  **File &gt; New Package**
2.  Enter **FractionAddition** as the package name and click OK.

> A _package_ is a folder with a specific layout that will hold all of the HTML files, behavior graph files, and other assets (such as images) for one or more tutors. 

You are now ready to add CTAT components to your interface. All CTAT components are available in the Components panel 
at the top-left of the editor window.

![](http://ctat.pact.cs.cmu.edu/images/wiki/html-component-panel.png)

If you don't see the list of components in the panel, click on the plus-sign ("+") to expand it. In the panel, there are two categories of CTAT components: **CTAT Composite** and **CTAT Standard**. These are the 
components included with CTAT that allow the HTML interface to communicate with the CTAT behavior recorder. The components in the last category, **HTML**, are _not_ CTAT components; they are standard HTML components that are not tutorable but are sometimes useful in interfaces.

## Adding CTAT Components

To construct your interface, click on a component in the Components panel, and drag it onto the background of your interface (the empty area in the center of the editor window).

**To add a component to your tutor:**

- Drag a component from the Components panel to the background; or
- Choose a component from the menu **Insert** > **CTAT Components**.

### Resize the interface 

You can change the dimensions of your tutor to be anything you'd like. To change the tutor dimensions, click on the background to select it, then use the mouse to resize it or scroll to the bottom of the Properties panel on the right to the **Position/Size** box and change the values for the width and height.

By default, the editor positions and sizes components using a 20px by 20px grid. You can disable **Snap to Grid** by clicking the grid icon on the tool bar or by selecting **Disable Snap to Grid** from the **Edit** menu.

![](http://ctat.pact.cs.cmu.edu/images/wiki/editor-toolbar-snap-icon.png)

_Snap to Grid icon in tool bar_


### Add the CTAT Text Input components

Next, you can add Text Input components to the background to represent the various fractions. (See [[CTATTextInput]] for detailed documentation.)

**To add a Text Input component:**

1.  Click the Text Input item in the Components panel and drop it on the background.
2.  Resize the component using the mouse.
3.  Set component parameters such as text alignment, font size, font face, and border visibility using 
the Properties panel on the right.
4.  **Enter a descriptive, unique ID name for the component (see below).**

![](http://ctat.pact.cs.cmu.edu/images/wiki/html-add-text-input.png)

_Adding and configuring a Text Input component_

> ![](http://ctat.pact.cs.cmu.edu/images/alert_32.gif) **Important:** 
>
> Make sure you enter a unique ID value for each component in your interface. The ID of the 
component is its identifier for tutoring. If there is a duplicate ID, your tutor will not know which component your student is interacting with and cause the tutor to not work properly.

Instead of doing this process for every Text Input component, you can do it for one and copy and paste the component on the background. If you use this method, remember that **every component must have a unique ID value**. Also, it is important that you name your components with meaningful names _before_ you create a behavior graph (rather than accepting the default names the editor assigns), as the ID values will be used in the graph. If you change the names later in the interface, you will have to change them in your behavior graphs, too.

After adding a number of Text Input components and positioning them on the stage, your interface might look like the one depicted below.

![The student interface, after adding Text Input components to the stage.](http://ctat.pact.cs.cmu.edu/images/wiki/partial-fraction-addition.png)

_The student interface, after adding Text Input components to the stage._

Next, we'll add instructional text, some lines, and hint and done buttons.

### Add instructional text and lines

Add text to your student interface using the CTAT **Text Field** component.

**To add text using a Text Field:**

1.  Click the Text Field item in the Components panel and drop it on the background.
2.  Double-click the Text Field, and enter your desired text.
3.  Set component parameters such as text alignment, font size, and font face using the Properties panel.

You can add text such as "Given Fractions", "Converted Fractions", and "Simplified Answer", as well as the + and = symbols. You may also want to title your tutor, and provide some brief instructions for the student. As with the Text Input components, you can create and set properties for one Text Field, then copy and paste to create the others.

Similarly, you can add lines to divide fractions using the **Container** component. 

**To add a line using a Container:**
1. Click the Container item in the Components panel and drop it on the background.
2. In the **Border** box in the Properties panel, set the **Width** to 2, and uncheck the **Btm**, **Left**, and **Right** boxes. This creates a container with one border that you can use as a line.
3. Resize the container to the appropriate width and a height of 5. (Disable snap-to-grid if necessary.)
4. Drag the line to position it between two of the boxes that represent a fraction.
5. With the line selected, click on the "Send to back" down arrow in the tool bar to ensure that the line is not on top of the text boxes with which students will need to interact.

![](http://ctat.pact.cs.cmu.edu/images/wiki/html-ui_build-partial.png)

_The interface after adding text and lines._

### Add hint and done buttons

Add the CommHintButton and CommDoneButton components by dragging an instance of each from the Components Panel to the stage.

![](/images/all_except_hint_window.png)
The interface after adding hint and done buttons

### Add a hint window

Add the CommHintWindow component by dragging an instance from the Components Panel to the stage.

![](/images/all_with_hint_window.png)
The interface after adding a hint window

## Preview your tutor

To connect your tutor to CTAT, you will need to first preview it. Preview your tutor by selecting **Control &gt; Test Movie**. The image below shows the tutor after previewing it.

![](/images/all_with_hint_window_preview.png)
Previewing the student interface

## Save your tutor

Save your tutor (.fla and .swf) to a directory in your CTAT Workspace (e.g., `<user>/ctatworkspace/FractionAddition/`).

## Next steps

Building an interface is the first step of making a tutor. The next step is to either create an **Example-tracing tutor** or a **cognitive tutor**. An **Example-tracing tutor** can be created in a relatively short amount of time without programming. It can also serve as a prototype for a cognitive tutor.

### Continue to:

-   [[Creating an example-tracing tutor for fraction addition|Creating-an-example-tracing-tutor]].
-   [Building a cognitive tutor for fraction addition](http://ctat.pact.cs.cmu.edu/tutorials/4.0/javacognitive)

