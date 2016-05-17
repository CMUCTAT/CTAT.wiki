How a Tutor Works
=================

To get started with tutoring and tutor authoring you need a little bit
of information on how we actually run a tutor and what a tutor is.

From Wikipedia: *An intelligent tutoring system (ITS) is a computer system that aims to provide immediate and customized instruction or feedback to learners, usually without intervention from a human teacher.*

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

![CTAT Tutor Overview](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcVUxFNjNvQWxGVDQ)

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

The best way to create a new HTML5 tutor is to use our wizard. This will
create a folder with all the files you need and a basic tutor that has
everything properly configured. You can access the wizard from within
the Behavior Recorder like such:

![Image of Yaktocat](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcdWxBY05PZjZxRUU)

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

![Image of Yaktocat](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcS0FOUUJpc2RvbFk)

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

![Image of Yaktocat](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcWFJyNlM1SzFhTjg)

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

![Image of Yaktocat](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYccklRODVsMnZEc0E)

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

![Image of Yaktocat](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM3ZiUGsydzVTUnc)

Manually Creating a Fraction Tutor Step by Step
===============================================

This is how to create a basic CTAT Tutor using HTML.

?1. Start a .html document. 1. Include the following:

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

?1. Adding CTAT components:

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

### [CTATAudioButton](CTATAudioButton)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commaudiobutton-as3.png)

Quick Example:

`<div id="audiobutton" class="CTATAudioButton" data-ctat-src="https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcTXZFc2hHZUx5VW8">Listen</div>`

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commaudiobutton-as3.png)

### [CTATButton](CTATButton)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commbutton-html.png)

Quick Example:

`<div id="button" class="CTATButton">Click Me</div>`

### [CTATDragNDrop](CTATDragNDrop)

![Image of Yaktocat](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcMmJsaTVGNGEwSDg)

Quick Example

`<div id="source" name="dndtest" class="CTATDragNDrop">`
 `<div id="dndtext1">Drag Me</div>`
 `<div id="dndtext2">Drag Me Too</div>`
`</div>`

### [CTATDoneButton](CTATDoneButton)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commdonebutton-as3.png)

Quick Example:

`<div id="done" class="CTATDoneButton">Done</div>`

### [CTATGroupingComponent](CTATGroupingComponent)

Quick Example:

`<div id="groupA" class="CTATGroupingComponent">Done</div>`

### [CTATHintButton](CTATHintButton)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commhintbutton-as3.png)

Quick Example:

`<div id="hint" class="CTATHintButton">Hint</div>`

### [CTATHintWindow](CTATHintWindow)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commhintwindow-as3.png)

Quick Example:

`<div id="hintwindow" class="CTATHintWindow">`
`</div>`

### [CTATNumberLine](CTATNumberLine)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commnumberline-as3.png)

Quick Example:

`<div id="numberline" class="CTATNumberLine">`
`</div>`

### [CTATScrollPaneComponent](CTATScrollPaneComponent)

Quick Example:

`<div id="scrollpane" class="CTATScrollPaneComponent">`
`</div>`

### [CTATSkillWindow](CTATSkillWindow)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commskillwindow-as3.png)

Quick Example:

`<div id="skillwindow" class="CTATSkillWindow">`
`</div>`

### [CTATHintWindow](CTATHintWindow)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commtable-as3.png)

Quick Example:

`<div id="table" class="CTATTable" data-num-rows="3" data-num-cols="2">`
`</div>`

### [CTATTextArea](CTATTextArea)

![Image of Yaktocat]http://ctat.pact.cs.cmu.edu/images/commtextarea-as3.png)

Quick Example:

`<div id="textarea" class="CTATTextArea">`
`</div>`

### [CTATTextInput](CTATTextInput)

![Image of Yaktocat]http://ctat.pact.cs.cmu.edu/images/commtextinput-as3.png)

Quick Example:

`<div id="textinput" class="CTATTextInput">`
`</div>`

### [CTATTextField](CTATTextField)

Note: this is the component to use for Tutor controlled text that should
be static for a student. It is also the text component that can display
HTML. Yes, it does understand all of the various tutoring options, but
they are unlikely to be used as the text itself is not modifyable by
students by default, but there is a way to make it editable via css.

Quick Example

`<div id="textfield" class="CTATTextField">`
`</div>`

### [CTATVideo](CTATVideo)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commvideo-as3.png)

Quick Example:

`<div id="videoplayer" class="CTATVideo" src="https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYceWtUUE9LTUtWZ28">`
`</div>`

### Check Boxes and Radio Buttons

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commcheckbox-as3.png)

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

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commcombobox-as3.png)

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

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commfractionbar-as3.png)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commpiechart-as3.png)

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

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commsubmitimagebutton-as3.png)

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

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commjumble-as3.png)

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

![Image of Yaktocat](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcaDFJY2JKRU92SkE)

We highly encourage you to use the Export feature available in the
Behavior Recorder. This will bring up a wizard that will guide you
through the process of packaging your tutor for a specific LMS. Please
consult the platform specific notes below for any information that will
help you once you've produced an LMS package with the wizard.

== Local Deployment (e.g. Apache or other webserver)

Most of the time you will want to use an LMS to run your tutor since it provides grading and better student tracking. But sometimes it might be useful to run a tutor by itself in a browser. In those cases you can execute your tutor from a browser served by a webserver. 

**WARNING!** It is very important to run your tutor from a an address in your browser that starts with http:// or https:// **You can not run a tutor by with something like: file://tutor.html** This will cause security violations when the tutor tries to load a BRD file.

![Image of Yaktocat](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcdUMyZWYydEh4cnc)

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

= Advanced Topics =

== Dynamic Interfaces ==

Steps in a behavior graph can be either student-performed (steps the
student should perform) or tutor-performed (steps that the tutor itself
should perform). While a student-performed step specifies behavior the
student should perform while using the tutor, a tutor-performed step
specifies an action that the tutor software will perform on the
interface. Tutor-performed steps are therefore powerful links that can
be used to complete problem-solving steps, make changes to the student
interface such as hiding or showing a widget, or perform other actions
that you specify.

[[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcRHViMGdFUXBrS0k,500px)]]

By default, demonstrated steps are stored in the behavior graph as
correct steps that a student should perform when using the tutor. Steps
such as these have an actor of student; that is, they are performed by
the student. For steps where the tutor performs the step, the actor is
the tutor itself—a tutor-performed action.

=== To specify a tutor-performed action ===

-   Create a new link (optional) - while in Demonstrate mode,
    demonstrate a step in the student interface. For steps that cannot
    be demonstrated (e.g., hiding an interface widget), create a blank
    step in the graph by right-clicking a node in the graph and choosing
    Add Blank Step.

-   Right-click (Windows) or Control+Click (Mac) on the action label of
    the link in the graph for which you'd like to specify a
    tutor-performed action.

-   Select Edit Student Input Matching

-   To the right of Actor, select '''Tutor (unevaluated)'''

[[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM1hubnp0aHFrQVk,475px)]]

Note: A tutor-performed action (TPA) can be evaluated or unevaluated. An
evaluated TPA is graded (as if the student performed the step), while an
unevaluated TPA is not graded. Use unevaluated TPAs for steps that
cannot be demonstrated, such as hiding, locking, and highlighting
widgets.

=== Timing of tutor-performed actions ===

A tutor-performed action can be state-triggered or link-triggered. This
option can be set at the bottom of the Edit Student Input Matching
dialog. If "On current state" is selected, the tutor-performed action
link is activated when the state preceding it becomes the current state.
If "On previous link" is selected, the tutor-performed action link is
activated when the link preceding it is traversed.

=== Often used TPAs ===

Each component supports a number of specific function calls but all
components support a common set of calls. Below is the total list of
common methods and their arguments:

-   '''SetVisible''' ()
-   Argument
    -   <String> true/false
-   Description, Show or hide the widget named by the selection
-   '''lock''' ()
-   Argument
    -   none
-   Description, Disable a component for input. This is reversible by
    calling unlock.
-   '''unlock''' ()
-   Argument
    -   none
-   Description, Enable a component for input. This is reversible by
    calling lock.
-   '''highlight''' ()
-   Argument
    -   none
-   Description, Show a yellow glowing highlight halo around the
    component. This is the same method as used by the tutoring engine to
    show to a user that a certain step should be taken.\
-   '''unhighlight''' ()
-   Argument
    -   none
-   Description, Remove a previously set highlight glow.

You can use the TPA methodology to simulate a remote procedure call. In
other words you can call your own functions directly from the graph. In
order to do so create a new empty link in the graph and open the matcher
window for that link. For the Selection enter "root", the Action can be
any function name you want to create in JavaScript and the Input field
can hold any string you want to send over to your interface. Make sure
that at the bottom of the matcher dialog window you set the Actor to
Tutor (unevaluated). You can see the matcher configuration we've used
for the corresponding JavaScript example below:

[[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM1hubnp0aHFrQVk,475px)]]

{{{
<html>
<head>
<link rel="stylesheet" href="http://ctat.pact.cs.cmu.edu/html5releases/latest/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="https://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://ctat.pact.cs.cmu.edu/html5releases/latest/ctat.min.js"></script>

<script>
 var myVars = 
 {
    question_file: "ctat-manual-tutor-creation-example-01.brd",
    tutoring_service_communication: "javascript"
 }; 

 function ctatOnload ()
 {
   initTutor(myVars);
 }

 function myFunction(anInput)
 {
   // call this function from the graph with S ("root"), A ("myFunction"), I ("Some Value")
 }
</script>
</head>
<body>

<div id="container" style="margin: 0px; padding: 0px; text-align:center; border: 1px solid black;">
    <div id="done-button" class="CTATDoneButton" style="position: absolute; top:0; left: 0; right: 0; bottom: 0; margin: auto;"></div>
</div>

</body>
</html>

}}}

== CORS Headers ==

At some point you might want to enable CORS headers in your Apache
installation. This ensures that your tutors can load assets from your
webserver no matter where you deployment. For more information on how to
enable this feature, please see the official
[http://www.w3.org/wiki/CORS\_Enabled\#For\_Apache CORS] documentation
for Apache and other servers.

[https://en.wikipedia.org/wiki/Cross-origin\_resource\_sharing From
Wikipedia]:

Cross-origin resource sharing (CORS) is a mechanism that allows
restricted resources (e.g. fonts) on a web page to be requested from
another domain outside the domain from which the resource originated.

A web page may freely embed images, stylesheets, scripts, iframes,
videos and some plugin content (such as Adobe Flash) from any other
domain. However embedded web fonts and AJAX (XMLHttpRequest) requests
have traditionally been limited to accessing the same domain as the
parent web page (as per the same-origin security policy). "Cross-domain"
AJAX requests are forbidden by default because of their ability to
perform advanced requests (POST, PUT, DELETE and other types of HTTP
requests, along with specifying custom HTTP headers) that introduce many
cross-site scripting security issues.

CORS defines a way in which a browser and server can interact to safely
determine whether or not to allow the cross-origin request. It allows
for more freedom and functionality than purely same-origin requests, but
is more secure than simply allowing all cross-origin requests. It is a
recommended standard of the W3C.

== Adding Internationalization Support ==

We provide a means for authors and LMS developers to add support for
alternative languages. Currently we provide a means for users to
override the static text each tutor uses. In order to override these
static strings all an author has to do is include a Javascript file or
JavaScript block as such:

{{{ var CTATLangagePack = { "HORIZONTAL" : "LR", // Accepted values are:
LR, RL "VERTICAL" : "TB", // Accepted values are TB, BT "LOADING" :
"Please wait while the tutor is being loaded", "NEXTPROBLEM" :
"Retrieving the Next Problem...", "TUTORDISCONNECTED" : "The tutor has
disconnected. Please refresh the page.", "OUTOFORDER" : "You need to do
other steps first, before doing the step you just worked on. You might
request a hint for more help.", "DONE" : "Done", "HINT" : "Hint", "NEXT"
: "Next", "PREVIOUS" : "Previous", "HIGHLIGHTEDSTEP" : "Instead of the
step you are working on, please work on the highlighted step.",
"NOTDONE" : "I'm sorry, but you are not done yet. Please continue
working." }; }}}

Please make sure this is added before the link tag that loads the
ctat.min.js library. For example, this would be a proper way to include
such a language pack file:

{{{
<script src="https://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://yourwebsite.com/german.language.js"></script>
<script src="http://ctat.pact.cs.cmu.edu/html5releases/latest/ctat.min.js"></script>

}}}

== Problem to Problem Navigation ==

Our API allows you to assign what we call a 'done processor'. It's a
function that gets called when the problem is finished. We consider a
problem finished when the student has clicked and traversed the done
step successfully. Of course this can be quite subtle since the graph or
the cognitive model might operate in suppressed feedback mode. In those
cases please consult our documentation on graph behavior. For most cases
however the meaning of 'done' and complete is pretty straightforward.

Assign a done processing function like this:

{{{ function myDoneFunction (aSummary) { // Inspect the problem summary
'aSummary' xml in case // you need to get more information about how
well the student // did

     document.location.href = "nextPage.html";

}

commShell.assignDoneProcessor ("myDoneFunction"); }}}

Normally the tutor will be configured by the ctatloader.js file to work
directly with the API of the LMS it runs in. In those cases you do not
have to worry about how to go to the next problem or how to finish a
sequence of problems. Use the code above only for those cases where you
want to have full control as to what the tutor does when the student
finished.

Your function will be called with a String argument called aSummary,
which contains a block of XML the LMS or any other system needs to know
the full state of the student within the context of the problem he or
she just finished. It might also contain information of previously
finished problems.

Example Problem Summary

{{{
<ProblemSummary ProblemName="birthday" CompletionStatus="complete" Correct="22" UniqueCorrect="22" UniqueCorrectUnassisted="22" Hints="0" UniqueHints="0" HintsOnly="0" Errors="0" UniqueErrors="0" ErrorsOnly="0" UniqueSteps="22" TimeElapsed="77450">
<Skills>
<Skill name="Choose_operation" category="Decimal-Addition-and-Subtraction" description="Choose operation" label="Choose operation" opportunityCount="1" pGuess="0.2" pKnown="0.68" pLearn="0.2" pSlip="0.1" />
<Skill name="Enter_addends" category="Decimal-Addition-and-Subtraction" description="Enter addends" label="Enter addends" opportunityCount="9" pGuess="0.2" pKnown="0.9999995" pLearn="0.2" pSlip="0.1" />
<Skill name="Enter_decimal_point" category="Decimal-Addition-and-Subtraction" description="Enter decimal point" label="Enter decimal point" opportunityCount="3" pGuess="0.2" pKnown="0.9856923" pLearn="0.2" pSlip="0.1" />
<Skill name="Sub_column_with_borrow" category="Decimal-Addition-and-Subtraction" description="Sub column with borrow" label="Sub column with borrow" opportunityCount="4" pGuess="0.2" pKnown="0.99742776" pLearn="0.2" pSlip="0.1" />
<Skill name="Sub_column_with_no_borrow" category="Decimal-Addition-and-Subtraction" description="Sub column with no borrow" label="Sub column with no borrow" opportunityCount="4" pGuess="0.2" pKnown="0.99742776" pLearn="0.2" pSlip="0.1" />
</Skills> </ProblemSummary> }}}

The meaning of the ProblemSummary attributes and skill elements are
described in more detail [ProblemSummary here]. The Skills list has the
same format as in the flashvars, but contains values updated after the
student interaction with the tutor.

The '''problem\_state''' parameter is an XML structure containing a
number of '''message''' elements which describe the current state of the
tutor. The LMS doesn't need to know or interpret the structure in any
way, it only needs to store it in some place, so it can send it back to
the tutor on request.

[=\#ts] == Using a Tutoring Service ==

Most users will prefer using what we call the onboard tracer, which is a
javascript implementation of our original Java based tracer code. For
some projects however you might choose to use the Java version,
especially if you want to use a cognitive model written in Jess. The
HTML5 tutors can use the Java tracer through a wrapper called the
Tutoring Service. If you've installed CTAT from our release page you
will have all the necessary tools to get started. Most importantly you
will need:

-   A web accessible place to store your BRD file

-   A batch file that starts the Tutoring Service with the appropriate
    command line arguments. For example the following template starts a
    generic Tutoring Service (on Windows):

{{{ java -DDebugCodes=tsltsp,tsltstp,collab -cp ".;..;lib\ctat.jar"
edu.cmu.pact.TutoringService.LauncherServer -t 1499 -h 8081 }}}

Our Java code can work with both Flash and HTML5 tutors, which is why
you see two port specifications. The one you will want to configure is
the -h port, since that is what you will use in your Javascript tutor
configuration.

{{{
<html>
<head>
<link rel="stylesheet" href="http://ctat.pact.cs.cmu.edu/html5releases/latest/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="https://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://ctat.pact.cs.cmu.edu/html5releases/latest/ctat.min.js"></script>

<script>

 var myVars = 
 {
   question_file: "ctat-manual-tutor-creation-example-01.brd",
   tutoring_service_communication: "http",
   remoteSocketURL: 'http://localhost',
   remoteSocketPort: '8081'
 }; 

 function ctatOnload ()
 {
   initTutor(myVars);
 }

</script>
</head>
<body>

<div id="container" style="margin: 0px; padding: 0px; text-align:center; border: 1px solid black;">
    <div id="done-button" class="CTATDoneButton" style="position: absolute; top:0; left: 0; right: 0; bottom: 0; margin: auto;"></div>
</div>

</body>
</html>

}}}

[=\#configuration]

== Tutor Configuration ==

In the previous tutor examples and fragments you've seen how you can set
some of the settings that determine how a tutor starts up and how it
should behave. The relevant part in your page to do so would look like:

{{{
<script>
 var myVars = 
 {
    question_file: "ctat-manual-tutor-creation-example-01.brd",
    tutoring_service_communication: "javascript"
 }; 

 function ctatOnload ()
 {
   initTutor(myVars);
 }
</script>
}}}

You can configure the tutor by providing values for predefined
configuration parameters. In the example above we use two of them to
tell the tutor where the brd file is located and how the tutor should
communicate with the example tracer code. There are many available
configuration parameters you can use to test and run your tutor in your
own webserver. Please be advised though that when you run via an LMS
(such as Moodle, EdX, Blackboard, etc) it is the LMS that will overwrite
the parameters as it sees fit.

In total we currently have the following configurable parameters
available:

||'''Parameter Name'''||'''Default
Value'''||'''Description'''||'''Overwritten by LMS?'''||
||admit\_code||"ies"|| ||yes|| ||authenticity\_token||"none"||||yes||
||auth\_token||"none"||Description||yes||
||BehaviorRecorderMode||"AuthorTimeTutoring"||Description||yes||
||class\_name||""||Description||yes||
||curriculum\_service\_url||""||Description||yes||
||dataset\_level\_name||""||Description||yes||
||dataset\_level\_name1||'Unit1'||Description||yes||
||dataset\_level\_type1||'unit'||Description||yes||
||dataset\_level\_type||"ProblemSet"||Description||yes||
||dataset\_name||"FlashLoggingTest\_xxx"||Description||yes||
||expire\_logout\_url||"none"||Description||yes||
||info||""||Description||yes||
||instructor\_name||"none"||Description||yes||
||instrumentation\_log||"off"||Description||yes||
||lcId||"none"||Description||yes|| ||Logging||"None"||'ClientToService'
, 'ClientToLogServer' , 'ServiceToLogServer' , 'ServiceToDisk' ,
'ServiceToDiskAndLogServer'||yes||
||log\_service\_url||"http://pslc-qa.andrew.cmu.edu/log/server"||Description||yes||
||log\_to\_disk\_directory||'.'||Description||yes||
||keyboard||'disabled'||Description||yes||
||problem\_name||"xxx"||Description||yes||
||problem\_position||"none"||Description||yes||
||problem\_started\_url||"none"||Description||yes||
||problem\_state\_status||"empty"||'empty', 'complete', or
'incomplete'||yes|| ||question\_file||""||Description||yes||
||refresh\_session\_url||"none"||Description||yes||
||remoteSocketPort||"80"||Description||yes||
||remoteSocketURL||"http://localhost"||Description||yes||
||restore\_problem\_url||"none"||Description||yes||
||reuse\_swf||"false"||Description||yes||
||run\_problem\_url||"none"||Description||yes||
||school\_name||"none"||Description||yes||
||SessionLog||"true"||Description||yes||
||session\_id||"none"||Description||yes||
||session\_timeout||"none"||Description||yes||
||skills||""||Description||yes|| ||source\_id||"PACT\_CTAT\_HTML5"||
"PACT\_CTAT\_HTML5" or 'HTML5'FLASH\_PSEUDO\_TUTOR' or
'CTAT\_JAVA\_TUTOR'|| yes||
||student\_interface||"none"||Description||yes||
||student\_problem\_id||"none"||Description||yes||
||study\_condition\_name||""||Description||yes||
||study\_condition\_type||""||Description||yes||
||study\_condition\_description||""||Description||yes||
||study\_name||"Study1"||Description||yes||
||target\_frame||"none"||Description||yes||
||TutorShopDeliveryMethod||"sendandload"||Description||yes||
||tutoring\_service\_communication||'javascript'||'socket' ,
'javascript' , 'http' , 'https' , 'applet' , 'websocket'||yes||
||user\_guid||"qa-test"||Description||yes||
||DeliverUsingOLI||false||Description||yes||
||ssl||"off"||Description||yes|| ||sui||""||Description||yes||
||centerTutor||false||Description||yes||
||previewMode||false||Description||yes||

== Embedding a BRD File ==

If necessary you can now include a BRD file directly into an html tutor
page.

-   Encode your BRD file using [https://www.base64encode.org/ this
    page], which will return an encoded string.
-   Prepend the following string to the encoded BRD you created in the
    previous step: '''data:file/brd;base64,'''
-   Configure the question\_file parameter with the complete string you
    just created, like so:

{{{ var myVars = { question\_file:
"data:file/brd;base64,PD94bWwgdmVyc2lvb ...",
tutoring\_service\_communication: "javascript" }; }}}

== Dynamically Generating CTATComponents ==

The current assumption is that all of the CTAT components needed for
your interface are already in the DOM when '''initTutor()''' is called.
If you would like to generate components dynamically, for example, based
on some other external specifications, then controlling when
'''initTutor()''' is called will likely be important. Typically,
'''initTutor()''' is called on the ready event, but it can be called at
other times when delivered through different Learning Management
Systems. If you dynamically generate components, then you might need to
overload '''initTutor()''' to make sure everything is called in the
correct order. To do this, simply define your own
'''initTutor(configuration)''' in the global environment and make sure
to call '''CTATTutor.initTutor(configuration)''' when you have finished
generating all of your CTAT components. For example:

{{{
<script>
function initTutor(configuration) {
  $.get('my_interface_information.xml').done(function(data) {
      // process 'data' which causes some new CTAT Components to be generated...
      CTATTutor.initTutor(configuration);
  });
}
</script>
}}}

= API =

Sometimes you might want to change something in the interface
dynamically or you might want to add your own code that responds to
tutoring events and takes specific action that isn't provided with the
CTAT library. We try to make our tutorable components as accessible and
as open as possible, so we've made our internal API accessible and we've
added a number of function calls that can help you gain more control
over the behavior of your tutor. For example in the past we've seen
authors who needed an external module that calculated additional student
performance data. That particular author used our event listening API to
monitor incoming messages from the tutoring engine. Others have used
events and API calls to add animation and visual effects to tutors.

== Global ==

-   '''initTutor''' ()
-   Arguments
    -   <Object> 
        Configuration object created with generateDefaultConfiguration
    -   <String> id of the tutor canvas, defaults to 'container'
        (Optional)
    -   <String> id of an html5 canvas, managed by the tutor and scaled
        to tutor area for backdrop drawing (Optional)

-   Returns
    -   None
-   Description

-   '''centerTutorContainer''' ()
-   Arguments
    -   None
-   Returns
    -   None
-   Description If you're using an absolute layout, in other words a
    fixed size tutor, then you can call this function to center the
    tutor on the page if the page has been resized. This function is
    called by default when the tutor starts

== Methods Supported by Every Component ==

For all the methods documented below they should be called on a
component instance. So for example:

{{{ var aComponent=commShell.findComponentInstance ("mytextbox");
aComponent.move (10,20); }}}

-   '''move(newX,newY)'''
-   Arguments
    -   <Integer>
    -   <Integer>
-   Returns
    -   None
-   Description

-   '''setSize()'''
-   Arguments
    -   <Integer> Width
    -   <Integer> Height
-   Returns
    -   None
-   Description

-   '''setVisible ()'''
-   Arguments
    -   <Boolean> TRUE | FALSE
-   Returns
    -   None
-   Description

-   '''setX ()'''
-   Arguments
    -   <Integer> X Coordinate
-   Returns
    -   None
-   Description

-   '''setY ()'''
-   Arguments
    -   <Integer> Y Coordinate
-   Returns
    -   None
-   Description

-   '''setWidth ()'''
-   Arguments
    -   <Integer> Width
-   Returns
    -   None
-   Description

-   '''setHeight ()'''
-   Arguments
    -   <Integer> Height
-   Returns
    -   None
-   Description

== CTATCommShell (class) Manually Grading and Processing Feedback ==

All of the functions in this sections are methods in the CTATCommShell
class and can be accessed through the global object commShell. So for
example the first function below would be called as:

{{{ commShell.gradeSAI ("button1","ButtonPressed","-1"); }}}

-   '''gradeSAI''' ()
-   Arguments
    -   <String> Selection
    -   <String> Action
    -   <String> Input
-   Returns
    -   None
-   Description

-   '''showFeedback''' ()
-   Arguments
    -   <String> Show this text or string in the hint window if
        available or any other component that has indicated it can
        handle feedback
-   Returns
    -   None
-   Description

-   '''assignFeedbackHandler''' ()
-   Arguments
    -   <Object> 
        processing function

-   Returns
    -   None
-   Description

-   '''assignGradingHandler''' ()
-   Arguments
    -   <Function> (String,CTATMessage), processing function, a function
        that will be called with two arguments: String: either CORRECT
        or INCORRECT and an object of type CTATMessage, which can be
        used to find out which component the grading result is meant
        for, what the feedback is and any suggested alternative steps in
        case of an INCORRECT. Please see the API documentation for
        CTATMessage for more information.
-   Returns
    -   None
-   Description, use this method to provide CTAT with a means to give
    you feedback on any custom components (divs, html widgets, etc) with
    respect to grading. This method is the processor called by the
    CommShell on processing the return result of gradeSAI. '''Note''':
    this method differens from assignAnonymousGradingProcessor in that
    the CommShell will not called the assigned grading handler if
    assignAnonymousGradingProcessor has assigned a global grading
    override function.

-   '''assignAnonymousGradingProcessor''' ()
-   Arguments
    -   <Function> (String,CTATMessage), processing function, a function
        that will be called with two arguments: String: either CORRECT
        or INCORRECT and an object of type CTATMessage, which can be
        used to find out which component the grading result is meant
        for, what the feedback is and any suggested alternative steps in
        case of an INCORRECT. Please see the API documentation for
        CTATMessage for more information.
-   Returns
    -   None
-   Description, use this method to provide CTAT with a means to give
    you feedback on any custom components (divs, html widgets, etc) with
    respect to grading. This method is the processor called by the
    CommShell on processing the return result of gradeSAI. '''Note''':
    if you assign a handler using this method than only this will be
    when receiving grading results.

-   '''assignDoneProcessor ''' ()
-   Arguments
    -   <Function> (String), processing function, a function that will
        be called when the tutor has determined the student has
        successfully completed the problem. See more elaborate
        documentation above
-   Returns
    -   None
-   Description, see above

== CTATShellTools (class) ==

-   '''findComponent''' ()
-   Arguments
    -   <String> aName
    -   <String> aCompName
-   Returns
    -   '''Object''' Returns a list of pointers to a object of type
        CTATComponent
-   Description, aCompName is only needed for component groups such as
    radio buttons. We only get the name of the component group, which is
    only half useful. The actual component name is also needed.

-   '''findComponentInstance''' ()
-   Arguments
    -   <String> aName
    -   <String> aCompName
-   Returns
    -   '''Object''' Returns a pointer to a object of type CTATComponent
-   Description, aCompName is only needed for component groups such as
    radio buttons. We only get the name of the component group, which is
    only half useful. The actual component name is also needed.

-   '''findComponentByClass''' ()
-   Arguments
    -   <String> aClass, the name of a class you want to get.
-   Returns
    -   '''Object''' Returns a pointer to a object of type CTATComponent
-   Description,

== CTATConfiguration (class) ==

-   '''setTutorWidth''' ()
-   Arguments
    -   <Object> 
        Configuration object created with generateDefaultConfiguration
    -   <Number> Tutor width in pixels

-   Returns
    -   None
-   Description
-   '''setTutorHeight''' ()
-   Arguments
    -   <Object> 
        Configuration object created with generateDefaultConfiguration
    -   <Number> Tutor width in pixels

-   Returns
    -   None
-   Description
-   '''setTutorDimensions''' ()
-   Arguments
    -   <Object> 
        Configuration object created with generateDefaultConfiguration
    -   <Number> Tutor width in pixels
    -   <Number> Tutor height in pixels

-   Returns
    -   None
-   Description

== CTATGlobalFunctions (class) ==

We've collected most globally used tutor specific functions in one
class. Please note that these are not utility or shell functions, for
those please consult the API documentation of CTATUtils and
CTATShellTools respectively. Using this class is very straightforward:

{{{ CTATGlobalFunctions.generateDefaultConfiguration (); }}}

You can see how we use the class in all the example tutors above.

-   '''generateDefaultConfiguration''' ()
-   Arguments
    -   None
-   Returns
    -   '''Object''' Returns a configuration object (CTATConfiguration)
        containing configuration key,value pairs
-   Description

-   '''isCTATObject=function''' ()
-   Arguments
    -   <Object> 
        Any Javascript object or variable

-   Returns
    -   <Boolean>
-   Description

-   '''getCTATClassname''' ()
-   Arguments
    -   <Object> 
        Any Javascript object or variable

-   Returns
    -   <String>
-   Description

== CTATMessage (class) ==

== CTATSAI (class) ==

== CTATScrim (class) ==

A class with only static methods that can be used to either block the
tutor for important feedback, ask the user an out-of-tutoring question
or show a warning. Typical usage is:

{{{ var myScrim = new CTATScrim(); myScrim.scrimUp('The scrim is up');
}}}

-   ''' scrimUp''' ()
-   Arguments
    -   <Object> 
        Any Javascript object or variable

-   Returns
    -   <None>
-   Description Pulls up the wait scrim.

-   '''waitScrimUp''' ()
-   Arguments
    -   <None> Any Javascript object or variable
-   Returns
    -   <None>
-   Description Pulls up the wait scrim displaying a pre-defined
    message. Please see the language pack section on how to configure
    that message

-   '''OKScrimUp()'''
-   Arguments
    -   <String> A static text
    -   <Object> 
        Function to call when the user clicks 'Ok'

-   Returns
    -   <None>
-   Description Pulls up a scrim with a dialog message of aMessage, and
    executes aFunction when the ok button is clicked.

-   '''confirmScrimUp(prompt, onYes, onNo)'''
-   Arguments
    -   <String> A static text
    -   <Object> 
        onYes: Function to call when the user clicks 'Yes'
    -   <Object> 
        onNo: Function to call when the user clicks 'No'

-   Returns
    -   <None>
-   Description Pulls up a scrim with a prompt message, and function
    handlers for clicking on yes/no buttons.

-   '''errorScrimUp(aMessage)'''
-   Arguments
    -   <String> Any sized static error text
-   Returns
    -   <None>
-   Description Pulls up a non-removable scrim displaying an error
    message aMessage.

-   '''warningScrimUp(aMessage)'''
-   Arguments
    -   <String> Any sized static warning text
-   Returns
    -   <None>
-   Description Pulls up scrim displaying a warning message aMessage,
    and may only be closed when the close button is clicked.

-   '''scrimDown()'''
-   Arguments
    -   <None>
-   Returns
    -   <None>
-   Description Pulls down the scrim if it is in a state that allows it
    to be pulled down.

== Events ==

Through our event mechanism developers can augment their tutor by
listening for either message traffic between the interface and the
tracer (or cognitive model) or be informed of important events that
arise from within the interface itself. Events are added through the
CommShell instance. Please note that you will only be notified of an
event, you will not be able to intercept or block these events (yet).

Example using a global listener:

{{{ commShell.addGlobalEventListener(processCTATEvent);

function processCTATEvent (anEvent,aMessage) { if
(anEvent=="StartState") { alert ("Start state finished, tutor ready for
input"); } } }}}

Example using a specific listener:

{{{
commShell.addEventListener("StartStateEnd",processStartStateFinished);

function processStartStateFinished (aMessage) { alert ("Start state
finished, tutor ready for input"); } }}}

Events as the result of an incoming tutoring message:

-   '''Start state finished'''
-   String: StartState
-   Description:
-   '''Interface received a StartStateEnd message'''
-   String: StartStateEnd
-   Description:
-   '''Problem done'''
-   String: ProblemDone
-   Description:
-   '''Process problem summary'''
-   String: ProblemSummary
-   Description:
-   '''Correct: Message'''
-   String: CorrectAction
-   Description:
-   '''Incorrect Message'''
-   String: InCorrectAction
-   Description:
-   '''Interface received a highlight message'''
-   String: HighlightMsg
-   Description:
-   '''Interface received an unhighlight message'''
-   String: UnHighlightMsg
-   Description:
-   '''Interface received an StateGraph message'''
-   String: StateGraph
-   Description:
-   '''Interface received an StartProblem message'''
-   String: StartProblem
-   Description:
-   '''Interface received an AssociatedRules message'''
-   String: AssociatedRules
-   Description:
-   '''Interface received an BuggyMessage message'''
-   String: BuggyMessage
-   Description:
-   '''Interface received an SuccessMessage message'''
-   String: SuccessMessage
-   Description:
-   '''Interface received an InterfaceAction message'''
-   String: InterfaceAction
-   Description:
-   '''Interface received an InterfaceIdentification message'''
-   String: InterfaceIdentification
-   Description:
-   '''Interface received an AuthorModeChange message'''
-   String: AuthorModeChange
-   Description:
-   '''Interface received an ResetAction message'''
-   String: ResetAction
-   Description:
-   '''Interface received an ShowHintsMessage message'''
-   String: ShowHintsMessage
-   Description:
-   '''Interface received an ConfirmDonemessage'''
-   String: ConfirmDone
-   Description:
-   '''Interface received an VersionInfo message'''
-   String: VersionInfo
-   Description:
-   '''Interface received an TutoringServiceAlert message'''
-   String: TutoringServiceAlert
-   Description:
-   '''Interface received an TutoringServiceError message'''
-   String: TutoringServiceError
-   Description:
-   '''Interface received an ProblemSummaryResponse message'''
-   String: ProblemSummaryResponse
-   Description:
-   '''Interface received an ProblemRestoreEnd message'''
-   String: ProblemRestoreEnd
-   Description:

Events as the result of the student interacting with the interface.
These events do not provide a pointer to a CTATMessage as the argument
to the callback.

-   '''Student requests a hint'''
-   String: RequestHint
-   Description:
-   '''Student presses the done button'''
-   String: DonePressed
-   Description: this event fires when the student clicks the done
    button. Note that if in the graph 'confirm done' is configured the
    interface will first display an OK/Cancel dialog before this event
    fires
-   '''Student has clicked the Next button in the hint window'''
-   String: NextPressed
-   Description:
-   '''Student has clicked the Previous button in the hint window'''
-   String: PreviousPressed
-   Description:
