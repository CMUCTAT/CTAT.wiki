[PageOutline(1-3,Contents,inline)](PageOutline(1-3,Contents,inline) "wikilink")

How a Tutor Works
=================

To get started with tutoring and tutor authoring you need a little bit
of information on how we actually run a tutor and what a tutor is.
[BR](BR "wikilink")

*' From Wikipedia*': ''An intelligent tutoring system (ITS) is a
computer system that aims to provide immediate and customized
instruction or feedback to learners, usually without intervention from a
human teacher. '' [BR](BR "wikilink")

Following the definition above you can split a tutor's functionality
into the user interface the student interacts with and the software that
generates the customized instruction and feedback. We call that last
part the tutoring engine.

When you build a tutor you create an HTML page that is the tutor
interface and you use our CTAT Behavior Recorder to demonstrate and
record the best possible way to solve a problem using your interface.
The output of this process is an HTML file (with additional css, js, etc
if you need it) and a BRD file (Behavior Recorder Diagram). To run the
tutor for a student you would either give the BRD and HTML file to an
LMS (See the section on LMSs below) or simply [\#configuration
configure] the html with the name of your BRD file and run it directly
from a web server.

Once you have a finished and configured HTML file you need to decide how
you will run the tutoring engine. There are two options. You could run
your html file in a browser and have it connect to a Tutoring Service. A
Tutoring Service is a Java application that contains the Java version of
our tutoring engine. It runs on a remote server and can be configured by
giving the proper parameter values in your HTML file. For more
information on how to do that, see the section: Using a Tutoring
Service. There is also Option 2, which is the default. In that
configuration the tutoring engine is built into our Javascript library
and will run in the browser. For most users this is the most ideal
option, but beware that for very large BRD files it might put a lot of
strain on the browser. If you wish to setup a system that uses a
tutoring service then please follow the instructions in the [\#ts
related section] below.

[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcVUxFNjNvQWxGVDQ,475px)](Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcVUxFNjNvQWxGVDQ,475px) "wikilink")

Overall Tutor Building Workflow
===============================

-   Download and install [CTAT](http://ctat.pact.cs.cmu.edu/) and start
    CTATforFlash.

-   Make a new HTML project with the wizard. It produces an HTML
    interface with the characteristics you want, and a behavior graph to
    manage tutor behavior

-   At which point, if you want to modify the interface, open the HTML
    file directly in a text editor and make the changes there

-   You can modify tutor behavior with the Demonstrate function of the
    Behavior Recorder

[=\#wizard]

The best way to create a new HTML5 tutor is to use our wizard. This will
create a folder with all the files you need and a basic tutor that has
everything properly configured. You can access the wizard from within
the Behavior Recorder like such:

[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcdWxBY05PZjZxRUU,475px)](Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcdWxBY05PZjZxRUU,475px) "wikilink")

What you need to get started
============================

All you should need to build HTML5 tutors with CTAT are the installed
authoring tools, a good text editor and this documentation. For those
who want to run experiments on their local machine it is wise to install
a version of the [Apache webserver](https://httpd.apache.org/). Most
users however end up uploading their tutors to a Learner Management
System (LMS) such as Tutorshop, EdX, Coursera, etc.

We recommend a good text editor, such as:

-   [Notepad++](https://notepad-plus-plus.org/)
-   [Sublime](https://www.sublimetext.com/)
-   [Emacs](https://www.gnu.org/software/emacs/)
-   [1](http://eclipse.org) has a good HTML editor

Throughout our set of examples we provide links to our Javascript
libraries and CSS file. However if you like you can download the latest
version here and include them manually:

-   [CTAT.css](http://ctat.pact.cs.cmu.edu/html5releases/latest/CTAT.css)
-   [JQuery](https://jquery.com)
-   [ctat.min.js](http://ctat.pact.cs.cmu.edu/html5releases/latest/ctat.min.js)
-   [ctatloader.js](http://ctat.pact.cs.cmu.edu/html5releases/latest/ctatloader.js)

Manually Creating an HTML Tutor
===============================

We are assuming you would like to create an intelligent tutor using only
HTML, meaning an HTML page with some associated CSS styles and some
JavaScript. The documentation in this page will help you create such a
tutor and show you how you can deploy the tutor on a variety of Learner
Management Systems (LMSs). Before we begin let's take a look at the two
main ways you might want to think about your tutor in HTML.

[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcS0FOUUJpc2RvbFk,475px)](Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcS0FOUUJpc2RvbFk,475px) "wikilink")

You might want to consider which tutor you would like to create
beforehand. One is not better than the other but we've noticed that
certain layouts are better for certain designs. For example, if you
intend to deploy on mobile platforms then we would suggestion you use a
tutor that scales with the page. These tend to be more basic tutors
where it is quite obvious how the content will be scaled and positioned
by something like Bootstrap. For more complicated tutors where you want
more control over the visual layout and navigation flow we would suggest
you use a fixed layout tutor as seen in option 2.

It is our experience from running many studies in classrooms that a good
rule of thumb is to make a fixed tutor no bigger than 920 pixels wide by
720 pixels high.

In general a tutor is a div with id "container" with any number of child
divs configured as CTAT components by our Javascript library. To tell
the library that a div is really a tutorable component you would do
something like this:

The id gives the component a unique name, which you will be using in the
behavior recorder and which forms what we call the selection part of the
SAI (More on SAIs in a different section). All you need besides a unique
id is a class, which does two things. It assigns appropriate CSS styles
to the div and it identifies the div as a CTAT component. At startup our
library will traverse the document and customize any div that has one of
our reserved CTAT class names assigned to it.

Let's look at a very basic fixed size tutor and see what is involved in
writing such a tutor. Here is the most basic tutor you could build:

(You can get the BRD file used in this example here:
[ctat-manual-tutor-creation-example-01.brd](http://ctat.pact.cs.cmu.edu/html5releases/examples/templates/ctat-manual-tutor-creation-example-01.brd).
Simply place it in the same directory as you've created the html file)

If you save the above HTML in a file and open that file in a browser,
you should see the following page with a single centered Done button.
This is what could be thought of as the most minimal tutor that could be
built. Please note that we use some CSS to have the Done button centered
in the interface. You might want to use a different way of laying out
your components.

[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcWFJyNlM1SzFhTjg,375px)](Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcWFJyNlM1SzFhTjg,375px) "wikilink")

Remember that so far we have been building a tutor using a fixed
absolute layout. This might not be the best way to design your tutor but
it works well for tutors that were designed from a rigid layout as
provided by paper and pencil test results. Below is a more complete
example of a fixed position tutor with a Done button, Hint button and
Hint window:

(You can get the BRD file used in this example here:
[ctat-manual-tutor-creation-example-01.brd](http://ctat.pact.cs.cmu.edu/html5releases/examples/templates/ctat-manual-tutor-creation-example-01.brd).
Simply place it in the same directory as you've created the html file)

If you cut and paste the above tutor HTML into an .html file and open
that file with your favorite browser you should see the tutor shown
below:

[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYccklRODVsMnZEc0E,375px)](Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYccklRODVsMnZEc0E,375px) "wikilink")

You can also mix and match fixed sized tutors with dynamic tutors,
documented further down in a separate section. All of our components
honor any CSS width and height parameters set in HTML. For example you
can create a fixed sized tutor, but within the tutor area you can keep
things scalable to fit the tutor size. Take a look at the code below,
which demonstrates how you can setup a control panel in the bottom of
your tutor using a table:

(You can get the BRD file used in this example here:
[ctat-manual-tutor-creation-example-01.brd](http://ctat.pact.cs.cmu.edu/html5releases/examples/templates/ctat-manual-tutor-creation-example-01.brd).
Simply place it in the same directory as you've created the html file)

As you can see from the screenshot below you end up with an optimal
layout giving you the maximum area in the top center to place any
problem specific components.

[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM3ZiUGsydzVTUnc,375px)](Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM3ZiUGsydzVTUnc,375px) "wikilink")

Manually Creating a Fraction Tutor Step by Step
===============================================

This is how to create a basic CTAT Tutor using HTML.

​1. Start a .html document. 1. Include the following:

` 1. required external libraries: jQuery:`

` 1. A link to our CSS file:`

` 1. A link to our JS library: (ctat.min.js is the result of 'grunt ctat' and includes everything)`

` 1. For a stand alone html tutor, follow the Javascript example below. This is the minimum you need to get a tutor started. You can either use the JQuery usage shown here or place the initTutor call in an onLoad.`

` 1. Somewhere in the `

<body>
, there will need to be a container

<div>
like this:

`   `` `\
`   The CTAT code will automatically add a canvas inside the container div for drawing purposes. If the author so desires this`\
`   canvas can be specified manually and will be used by the tutor as long as the id is set to "main-canvas"`\
`   `

​1. Adding CTAT components:

` 1. Add a `

<div>
component with a unique id and one of our component name in the class
list. For example:

` 1. Component parameters can be changed with additional attributes on the div with a data-ctat- prefix.  For example to make #my_button untutored:`

`   * Supported parameters:`\
`     * data-ctat-tutor="true|false"`\
`     * data-ctat-show-feedback="true|false"`\
`     * data-ctat-disable-on-correct="true|false"`\
`     * data-ctat-show-hint-highlight="true|false"`\
` 1. Changing look:`\
`   1. positioning can be handled in the style parameter of defining `

<div>

`   1. Look and feel parameters should be set using css.  For example:`

 1. Do not forget to add a hint button and a hint window, for example
something like the following: 1. A Done button should also be included
in most tutors:

Component Specific Notes
========================

Parameters of all tutorable components
--------------------------------------

-   **Show Hint Highlight**, Whether or not the component becomes
    highlighted when a hint is displayed that corresponds to the
    component

-   **Tutor Component**, Options are Tutor, Tutor but no visual
    feedback, or Do not tutor. With Tutor, a component is both
    highlighted or its text turns red or green after the student
    interacts with it. When set to Tutor but no visual feedback, the
    interactions cause tutoring to occur within CTAT, but no visual
    feedback appears in Flash. The component lock, however, on a correct
    attempt, and hint requests concerning that component will appear.
    With Do not tutor, the component acts as if it were a standard Flash
    component: interacting with the component does not trigger
    example-tracing to occur within CTAT, nor does it show visual
    feedback or lock.

-   **Disable on Correct**, Controls whether or not the component will
    lock after a correct attempt. Note that this parameter will override
    the setting in the behavior graph Lock Widgets on Correct Action.
    Both default to true. If a behavior graph is set to suppress
    feedback, the component will never lock regardless of this
    parameter's setting.

Parameters of all components with visible text
----------------------------------------------

-   Font Bold
-   Font Face
-   Font Italic
-   Font Size
-   Font Underlined
-   Text Align, Options are Left, Right, Center, and Justified
-   Text Color

Parameters of all text input components
---------------------------------------

-   Background Color
-   Disabled Background Color
-   Disabled Text Color

Standard Components
-------------------

### Audio Button

[Image(http://ctat.pact.cs.cmu.edu/images/commaudiobutton-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commaudiobutton-as3.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Border Roundness || css || || Font
Bold || css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Font Face || css || || Text Align || css || ||
Text Color || css || || Sound File || data-ctat-src || || Label Text ||
*missing* ||

[=\#tutorComponent **Tutor Component:**] In HTML the values for
data-ctat-tutor and data-ctat-show-feedback are or and used in
combination are equivalent to , , and . If data-ctat-tutor=false, then
the data-ctat-show-feedback is ignored.

### Button

[Image(http://ctat.pact.cs.cmu.edu/images/commbutton-html.png)](Image(http://ctat.pact.cs.cmu.edu/images/commbutton-html.png) "wikilink")

Example:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Border Roundness || css || || Label Text || [\#labelButton] ||
[=\#labelButton **Labeling Buttons:**] In HTML, put the initial text in
the

### Image Button

[Image(http://ctat.pact.cs.cmu.edu/images/commimagebutton.png)](Image(http://ctat.pact.cs.cmu.edu/images/commimagebutton.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Border Roundness || css || || Font
Bold || css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Label Text || [\#labelButton] || || Normal Image || || || Hover Image ||
|| || Click Image || || || Disabled Image || || || Load image from || ||
|| Scaling || || [=\#labelButton **Labeling Buttons:**] In HTML, put the
initial text in the

### Drag N Drop

[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcMmJsaTVGNGEwSDg,300px)](Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcMmJsaTVGNGEwSDg,300px) "wikilink")

For basic usage, create the CTATDragNDrop as you would normally for any
other component: make a div and assign it the CTATDragNDrop class. To
put things in the CTATDragNDrop, just add them as children to that div.
div's work best as children, but any non-interactive html should work.
Use the name attribute to associate groups of CTATDragNDrops as they
will only accept items from other CTATDragNDrops with the same name
attribute. Like many of the other complex components (CTATPieChart,
CTATFractionBar, CTATJumble, and CTATNumberLine), using a CTATSubmit
button is advised. When using a CTATSubmit button, it is recommended to
add data-ctat-tutor="false" on all of the target components.

Basic Example to setup the source area:

Basic example to setup the sink or target area:

In the example above the tutor will grade the sink div area whenever an
item is dragged into it. If you would rather provide a submit button
allowing users to choose when they evaluate the sink area then configure
the divs as such:

Setup of the source area for a submit button:

Setup the sink or target area for a submit button:

Now you can add a submit button component and tell it which of the drag
and drop areas need to be graded when clicked:

Full Example

Parameters:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Border Padding || css || || Cell Padding || css || || Children || **add
as child entities** || || Group Name || name || || Background Color ||
css || || Background Transparency || css || || Border Roundness || css
|| || Draw Border || css || || Label Text || *unsupported*, use css/html
|| || Max Number of Children|| data-ctat-max-cardinality ||

### Done Button

[Image(http://ctat.pact.cs.cmu.edu/images/commdonebutton-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commdonebutton-as3.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Border Roundness || css || || Label Text || [\#labelButton] ||
[=\#labelButton **Labeling Buttons:**] In HTML, put the initial text in
the

### Grouping Component

Example:

### Hint Button

[Image(http://ctat.pact.cs.cmu.edu/images/commhintbutton-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commhintbutton-as3.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Label Text || [\#labelDone] || [=\#labelDone
**Labeling Done Button:**] Use Language Pack to change this label.

### Hint Window

[Image(http://ctat.pact.cs.cmu.edu/images/commhintwindow-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commhintwindow-as3.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Font Bold || css || || Font Face || css || ||
Font Italic || css || || Font Size || css || || Font Underlined || css
|| || Text Align || css || || Text Color || css || || Next Label ||
[\#labelDone] || || Previous Label || [\#labelDone] || || Background
Color || css || || Border Color || css || [=\#labelDone **Labeling Done
Button:**] Use Language Pack to change this label.

### Number Line

[Image(http://ctat.pact.cs.cmu.edu/images/commnumberline-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commnumberline-as3.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Tickmark Step (Large) || *missing*, set with SAI || || Tickmark Step
(Small) || *missing*, set with SAI || || Controllers for Denominator ||
*missing* || || Controllers for Large Tickmarks || *missing* || ||
Controllers for Max || *missing* || || Controllers for Min || *missing*
|| || Controllers for Small Tickmarks || *missing* || || Maximum ||
data-ctat-maximum || || Minimum || data-ctat-minimum || || Disable on
Correct, Entry Limit || data-ctat-max-points (work-in-progress) || ||
Background Color || css || || Background Transparency || css || ||
Border Roundness || css || || Draw Border || css || || Label Text ||
*unsupported*, use css/html || || Show Base || css || || Point Size ||
data-ctat-point-size [\#nlPoint] || || \~\~Small Tickmark Size\~\~ ||
*missing*, width: css || || \~\~Small Tickmark Color\~\~ || css || ||
Show Small Tickmark Labels || css || || \~\~Large Tickmark Size\~\~ ||
*missing*, width: css || || \~\~Large Tickmark Color\~\~ || css || ||
Show Large Tickmark Labels || css || || \~\~Denominator Tickmark
Color\~\~ || *missing*, width:css || || \~\~Denominator Tickmark
Color\~\~ || css || || Snap to Tickmarks || data-ctat-snap || ||
Orientation (degrees) || data-ctat-rotation ||

### ScrollPane Component

Example:

### Skill Window

[Image(http://ctat.pact.cs.cmu.edu/images/commskillwindow-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commskillwindow-as3.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Font Bold || css || || Font Face || css || ||
Font Italic || css || || Font Size || css || || Font Underlined || css
|| || Text Color || css || || Border Roundness || css || || Threshold
Vertical Bar || css? || || Skill Bar Border Color || css? || || Skill
Bar Color || css || || Skill Mastery Color || css || || Skill Bar Width
|| css || || Show Scroll Bar || css ||

### Table

[Image(http://ctat.pact.cs.cmu.edu/images/commtable-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commtable-as3.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Number of Rows || data-num-rows || ||
Number of Columns || data-num-cols ||

### Text Area

[Image(http://ctat.pact.cs.cmu.edu/images/commtextarea-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commtextarea-as3.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Background Color || css || || Background Transparency || css || ||
Disabled Background Color || css || || Disabled Text Color || css || ||
Show Border || css || || Tab on Enter || data-ctat-tab-on-enter || ||
Display HTML text || (use CTATTextField to display HTML) || || Border
Style || css || || Solid Border Color || css || || Max Characters ||
maxlength || || Rows || rows || || Columns || cols || || Restrict Values
|| || || Show Scrollbars || css || || Padding (pixels) || css || || Text
|| (use CTATTextField to display non-editable text) || || Border
Roundness || css ||

### Text Input

[Image(http://ctat.pact.cs.cmu.edu/images/commtextinput-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commtextinput-as3.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Background Color || css || || Background Transparency || css || ||
Disabled Background Color || css || || Disabled Text Color || css || ||
Display HTML text || (use CTATTextField to display HTML) || || Show
Border || css || || Padding (pixels) || css || || Text || (use
CTATTextField to display non-editable text) || || Border Roundness ||
css ||

### Text Field

Note: this is the component to use for Tutor controlled text that should
be static for a student. It is also the text component that can display
HTML. Yes, it does understand all of the various tutoring options, but
they are unlikely to be used as the text itself is not modifyable by
students by default, but there is a way to make it editable via css.

### Video Player

[Image(http://ctat.pact.cs.cmu.edu/images/commvideo-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commvideo-as3.png) "wikilink")

Example:

Parameters:

||=Parameter=||=HTML=|| || Show Controls || data-showcontrols || ||
AutoPlay || data-autoplay || || Scaling || *not implemented yet* || ||
Captions URL || *not implemented yet* || || Video URL || src || ||
Border Roundness || css ||

### Check Boxes and Radio Buttons

[Image(http://ctat.pact.cs.cmu.edu/images/commcheckbox-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commcheckbox-as3.png) "wikilink")

By default all CTATCheckBoxes will be in *checkBoxGroup* and all
CTATRadioButtons will be in *radioButtonGroup*. To change the group, set
the **name** attribute of the defining

<div>
. For example:

It is a really good idea to set the *name* attribute as it is used as
the Selection in the SAI.

Parameters (Checkbox):

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Label Text || [\#labelCheck] || || Label Placement
(Right/Left/Bottom/Top) ||data-ctat-label-placement || || Group Name ||
name || [=\#labelCheck **Labeling Check Boxes:**] In HTML, put the
initial text in the

Parameters (Radio Button):

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Label Text || [\#labelRadio] || || Label Placement
(Right/Left/Bottom/Top) || data-ctat-label-placement || || Group Name
||name || [=\#labelRadio **Labeling Radio Boxes:**] In HTML, put the
initial text in the

### Combo Box

[Image(http://ctat.pact.cs.cmu.edu/images/commcombobox-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commcombobox-as3.png) "wikilink")

Use the <option> tag to list options. Example:

Parameters:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Labels || [\#labelCombo] || || Number of Visible Rows || data-ctat-size
|| || Evaluate First Item || *missing* || || Label Divider Character ||
[\#labelCombo] || [=\#ComboSize **Combobox width:**] The size of the
popped up window is controlled by the browser/OS and can not be
modified.

[=\#labelCombo **Labeling Combo Boxes:**] In HTML, put the initial text
in the

### Fraction Bar and Pie Chart

[Image(http://ctat.pact.cs.cmu.edu/images/commfractionbar-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commfractionbar-as3.png) "wikilink")

[Image(http://ctat.pact.cs.cmu.edu/images/commpiechart-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commpiechart-as3.png) "wikilink")

To set the initial value of these components use the **data-ctat-value**
attribute:

Parameters:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Controllers for Denominator || data-ctat-ctrl-denominator || ||
Controllers for Numerator || data-ctat-ctrl-numerator || || Controllers
for Partitions || data-ctat-ctrl-partition || || Border Padding || css
|| || Color || css || || Color Alpha || css || || Deselected Color ||
css || || Deselected Alpha || css || || Explode Distance ||
data-ctat-explode || || Value || data-ctat-value || || Background Color
|| css || || Background Transparency || css || || Border Roundness ||
css || || Draw Border || css || || Label Text || *unsupported*, use
css/html || || Show Base || css || || Piece Border Thickness || css ||
|| Piece Border Color || css || || Drop Shadow Distance ||
data-ctat-shadow-distance ||

### Submit Button

[Image(http://ctat.pact.cs.cmu.edu/images/commsubmitimagebutton-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commsubmitimagebutton-as3.png) "wikilink")

Use **data-ctat-target** attribute to specify what it is submitting:

In the case of grouped check/radio buttons, use the **name**.

Parameters:

||=Parameter=||=HTML=|| || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Target Component || data-ctat-target || || Border Roundness || css || ||
Label Text || [\#labelSubmitButton] || [=\#labelSubmitButton **Labeling
Submit Buttons:**] In HTML, put the initial text in the

### Jumble

[Image(http://ctat.pact.cs.cmu.edu/images/commjumble-as3.png)](Image(http://ctat.pact.cs.cmu.edu/images/commjumble-as3.png) "wikilink")

Note: this component is still in development as the interaction in HTML
is a bit different than in Flash.

Simply add child

<div>
's to be arranged:

||=Parameter=||=HTML=|| || Tutor Component || data-ctat-tutor,
data-ctat-show-feedback [\#tutorComponent] || || Show Hint Highlight ||
data-ctat-show-hint-highlight || || Disable On Correct ||
data-ctat-disable-on-correct || || Font Bold || css || || Font Face ||
css || || Font Italic || css || || Font Size || css || || Font
Underlined || css || || Text Align || css || || Text Color || css || ||
Border Padding || css || || Cell Padding || css || || Jumble Alignment
|| css || || Jumble Orientation || css || || Jumble Text Items || **Just
add child div's** (must have id attribute) || || Animation Speed ||
**invalid**[\#JumbleAnimation] || || Background Color || css || ||
Background Transparency || css || || Disabled Background Color || css ||
|| Border Roundness || css || || Draw Border || css || || Label Text ||
*unsupported*, use css/html || || Show Insertion Marker || css ||

Working With Logging
====================

If you are building tutors you most likely want to be able to find out
how well your students are doing. CTAT tutors are equipped with a
logging module that can transcribe all user interaction to a logging
service such as [DataShop](https://pslcdatashop.web.cmu.edu/). There are
various way this can be accomplished. By default the tutor starts a copy
of the Logging Library which will try to contact a log service url (if
provided). Most if not all user interaction can be logged automatically
using this mechanism and the author doesn't need to intervene other than
to configure the tutor with some basic information as to the context of
a specific problem, class, school, etc.

Authors can also manually call the logging library embedded in the tutor
and add custom events to be logged. For more information on how to
manually drive the logging library please consult the [Logging
Documentation](http://pact-cvs.pact.cs.cmu.edu:8052/trac-ctat/wiki/Logging%20and%20Standalone%20JavaScript%20Logging%20Library)
page.

Deploying Your Tutor
====================

When providing your tutor to one of the many existing Learner Management
Systems (LMSs), you will be providing the exact same page as you've
created before. Please notice how we do not make a configuration call to
set the name of the BRD or any other configuration like logging options.
The ctatloader in collaboration with the specific deployment environment
will take care of all these steps.

See below for a typical example:

When building your html tutor file, please take the following criteria
into account if you want to deploy to one of the listed LMSs:

-   Always use a https source for external files, e.g. css and js files
    not bundled with your tutor. For example
    <https://code.jquery.com/jquery-2.1.4.min.js> is a valid url to use
    but <http://code.jquery.com/jquery-2.1.4.min.js> will not work. This
    is due to the fact that code.jquery.com does not provide proper
    headers when serving the file resulting in a cross origin error.

-   Make sure you know which parameters will be picked up from the ones
    coded in your html file and which ones will be overwritten by the
    LMS. For example in the example above the question\_file parameter
    is only used in what we call standalone mode, where you run your
    tutor through your own webserver. In every other case the BRD file
    name will be provided by the LMS you're running on.

[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcaDFJY2JKRU92SkE,475px)](Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcaDFJY2JKRU92SkE,475px) "wikilink")

We highly encourage you to use the Export feature available in the
Behavior Recorder. This will bring up a wizard that will guide you
through the process of packaging your tutor for a specific LMS. Please
consult the platform specific notes below for any information that will
help you once you've produced an LMS package with the wizard.

== SCORM (Moodle, Blackboard)

Currently we support SCORM 1.2, which is compatible with most platforms
that support SCORM packages. We have tested our code against Moodle and
Blackboard but we expect any other system to behave similarly that
supports SCORM.

-   For blackboard please see [this
    page](https://en-us.help.blackboard.com/Learn/9.1_2014_04/Instructor/090_Course_Content/010_Create_Content/025_Add_Content_Packages)
    for detailed information

-   For Moodle, please consult the following
    [documentation](https://docs.moodle.org/30/en/SCORM_FAQ)

== LTI

-   In TutorShop, upload your behavior graph (.brd) and user interface
    files using the Packages screens. For simplicity, use a package name
    that has no spaces or special characters.
-   In TutorShop, define the problem sets your package provides; again
    it's helpful to use problem set names that have no spaces or special
    characters.
-   In TutorShop, create or edit a school instance for your integration.
    You need to fill in 2 items on the school Settings page; remember
    these values for use with the LMS:

` 1. Consumer Key`\
` 2. Consumer Secret `

-   In Open edX (the LTI Consumer LMS), go to advanced options, then LTI
    Passports. Enter the Consumer Key and Secret in the following
    format: CTAT:client\_key:client\_secret.
-   In the LTI Unit being added to the course, enter "CTAT" as the LTI
    ID and add the Provider URL in the following format:
    <https://tutorshop.web.cmu.edu/run_lti_problem_set/Package-Name/Problem-Set>.

Note that you don't have to put "CTAT" as the first item in the
passport. The idea is you have to choose an LTI ID, "CTAT" is a good
default to make the passport unique and tracable to a tutor, it can be
anything, you just need to make sure you use the same one in the LTI
units afterwards. So an LTI passport is just a way edX created so you
don't have to put the consumer key and secret on each LTI unit, you
store them in the course settings associated with an ID and then just
use the ID. Thanks for updating the instructions.

== OLI

Integration with OLI can be quite elaborate if you start from a fresh
new curriculum. The documentation for this process is therefore quite
substantial and we provide a full version in its own location. For
information on how to import the generated tutor package please navigate
to the official
[<https://docs.google.com/document/d/12TFKL_atZnD___E0mRrGmK1RASxYm9LN6hQR0iOI7Uo/edit>\#
OLI deployment documentation]. For information on how the CTAT team
directly imports tutors please click
[Here](http://pact-cvs.pact.cs.cmu.edu:8052/trac-ctat/wiki/OLI) to
navigate to the OLI deployment documentation.

== OpenEdX (XBlock)

Advanced Topics
===============

Dynamic Interfaces
------------------

Steps in a behavior graph can be either student-performed (steps the
student should perform) or tutor-performed (steps that the tutor itself
should perform). While a student-performed step specifies behavior the
student should perform while using the tutor, a tutor-performed step
specifies an action that the tutor software will perform on the
interface. Tutor-performed steps are therefore powerful links that can
be used to complete problem-solving steps, make changes to the student
interface such as hiding or showing a widget, or perform other actions
that you specify.

![CTAT Tutor Overview](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcRHViMGdFUXBrS0k,500px)](Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcRHViMGdFUXBrS0k)

[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcRHViMGdFUXBrS0k,500px)](Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcRHViMGdFUXBrS0k,500px) "wikilink")

By default, demonstrated steps are stored in the behavior graph as
correct steps that a student should perform when using the tutor. Steps
such as these have an actor of student; that is, they are performed by
the student. For steps where the tutor performs the step, the actor is
the tutor itself
