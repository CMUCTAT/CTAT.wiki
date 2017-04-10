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

Getting Started
---------------

The first step in building a student interface is to open the [**CTAT HTML Editor**](http://cdn.ctat.cs.cmu.edu/html-editor/editor.html) in a separate tab or browser window.

Once you've launched the editor, create a new package for your interface:

1.  **File &gt; New Package**
2.  Enter **FractionAddition** as the package name and click OK.

> A _package_ is a folder with a specific layout that will hold all of the HTML files, behavior graph files, and other assets (such as images) for one or more tutors. 

You are now ready to add CTAT components to your interface. All CTAT components are available in the Components panel 
at the top-left of the editor window.

![](http://ctat.pact.cs.cmu.edu/images/wiki/html-component-panel.png)

If you don't see the list of components in the panel, click on the plus-sign ("+") to expand it. In the panel, there are two categories of CTAT components: **CTAT Composite** and **CTAT Standard**. These are the 
components included with CTAT that allow the HTML interface to communicate with the CTAT behavior recorder. The components in the last category, **HTML**, are _not_ CTAT components; they are standard HTML components and are not tutorable.

> **Note**
>
> You can find a version of the Fraction Addition interface available for download 
[here](https://github.com/CMUCTAT/CTAT/blob/master/Examples/FractionAddition.html). Click on the **Raw** button, 
then save the browser page to your package folder in your CTAT Workspace (e.g., 
`<ctatworkspace>\FractionAddition\HTML\FractionAddition.html`).

Adding CTAT Components
----------------------

To construct your interface, click on a component in the Components panel, and drag it onto the background of your interface (the empty area in the center of the editor window).

**To add a component to your tutor:**

- Drag a component from the Components panel to the background; or
- Choose a component from the menu **Insert** > **CTAT Components**.

### Resize the interface 

You can change the dimensions of your tutor to be anything you'd like. To change the tutor dimensions, click on the background to select it, then use the mouse to resize.

### Add the CTAT Text Input components

Next, you can add Text Input components to the background to represent the various fractions. (See [[CTATTextInput]] for documentation.)

![](http://ctat.pact.cs.cmu.edu/images/images/ide_small.png)

_Adding and configuring a Text Input component_

### To add a Text Input component:

1.  Click the Text Input item in the Components panel and drop it on the background.
2.  Resize the component using the mouse.
3.  Set component parameters such as text alignment, font size, font face, and border visibility using 
the Properties panel on the right.
4.  **Enter a descriptive, unique ID name for the component (see below).**

![Setting the ID of the component](http://ctat.pact.cs.cmu.edu/images/images/instance_name.png)

_Setting the ID of the CTAT Text Input component._

> ![](http://ctat.pact.cs.cmu.edu/images/alert_32.gif) **Important:** 
>
> Make sure you enter a unique ID name to each component in your interface. The ID name of the 
component is its identifier for tutoring. So more than one component with the same name will cause the tutor to not work properly.

Instead of doing this process for every component instance, you can do it for one and copy and paste the instance on the stage. If you use this method, remember: **every component instance must have a unique name**. If there is a duplicate instance name, your tutor will not know which component instance your student is interacting with.

After adding a number of Text Input components and positioning them on the stage, your interface might look like the one depicted below.

![](/images/commtextinputs.png)

_The student interface, after adding Text Input to the stage._

Next, we'll add instructional text, some lines, and hint and done buttons.

### Add instructional text and lines

Add text to your student interface using the **Text Tool**.

### To add text using the Text Tool:

1.  Click the Text Tool icon in the Tools Panel.
2.  Either click once on the stage, or draw a box for the text, and enter your desired text.

You can add text such as "Given Fractions", "Converted Fractions", and "Simplified Answer", as well as the + and = symbols. You may also want to title your tutor, and provide some brief instructions for the student.

Similarly, add lines to divide fractions using the **Line Tool**. Set the line's stroke height and style in the shape properties panel.

![](/images/tools.png)
The text and line tools

![](/images/commtextinputs_and_text.png)
The interface after adding text and lines

### Add hint and done buttons

Add the CommHintButton and CommDoneButton components by dragging an instance of each from the Components Panel to the stage.

![](/images/all_except_hint_window.png)
The interface after adding hint and done buttons

### Add a hint window

Add the CommHintWindow component by dragging an instance from the Components Panel to the stage.

![](/images/all_with_hint_window.png)
The interface after adding a hint window

4. Preview your tutor
---------------------

To connect your tutor to CTAT, you will need to first preview it. Preview your tutor by selecting **Control &gt; Test Movie**. The image below shows the tutor after previewing it.

![](/images/all_with_hint_window_preview.png)
Previewing the student interface

5. Save your tutor
------------------

Save your tutor (.fla and .swf) to a directory in your CTAT Workspace (e.g., `<user>/ctatworkspace/FractionAddition/`).

6. Next steps
-------------

Building an interface is the first step of making a tutor. The next step is to either create an **Example-tracing tutor** or a **cognitive tutor**. An **Example-tracing tutor** can be created in a relatively short amount of time without programming. It can also serve as a prototype for a cognitive tutor.

### Continue to:

-   [[Creating an example-tracing tutor for fraction addition|Creating-an-example-tracing-tutor]].
-   [Building a cognitive tutor for fraction addition](http://ctat.pact.cs.cmu.edu/tutorials/4.0/javacognitive)

