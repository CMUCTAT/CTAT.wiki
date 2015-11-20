= HTML Tutor Authoring =

[[PageOutline(1-2,Contents,inline)]]

= Setting up a Local Authoring Environment =

Since you will be creating web pages that will at some point connect to, and live on, web servers, it is best to setup an environment that allows you to test the tutors as close to what it would be like when they are deployed. It is possible to run your tutors directly from your hard drive in a browser but we highly recommend that you use a webserver installed on your development machine. The easiest is to use the [https://httpd.apache.org/ Apache] web server. For some advanced settings and configurations, see the Advanced Topics below.

= Manually Creating an HTML Tutor =

We are assuming you would like to create an intelligent tutor using only HTML, meaning an HTML page with some associated CSS styles and some JavaScript. The documentation in this page will help you create such a tutor and show you how you can deploy the tutor on a variety of Learner Management Systems (LMSs). Before we begin let's take a look at the two main ways you might want to think about your tutor in HTML.

[[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcS0FOUUJpc2RvbFk,475px)]]

You might want to consider which tutor you would like to create beforehand. One is not better than the other but we've noticed that certain layouts are better for certain designs. For example, if you intend to deploy on mobile platforms then we would suggestion you use a tutor that scales with the page. These tend to be more basic tutors where it is quite obvious how the content will be scaled and positioned by something like Bootstrap. For more complicated tutors where you want more control over the visual layout and navigation flow we would suggest you use a fixed layout tutor as seen in option 2. 

It is our experience from running many studies in classrooms that a good rule of thumb is to make a fixed tutor no bigger than 920 pixels wide by 720 pixels high.

In general a tutor is a div with id "container" with any number of child divs configured as CTAT components by our Javascript library. To tell the library that a div is really a tutorable component you would do something like this:

{{{
<div id="done-button" class="CTATDoneButton"></div>
}}}

The id gives the component a unique name, which you will be using in the behavior recorder and which forms what we call the selection part of the SAI (More on SAIs in a different section). All you need besides a unique id is a class, which does two things. It assigns appropriate CSS styles to the div and it identifies the div as a CTAT component. At startup our library will traverse the document and customize any div that has one of our reserved CTAT class names assigned to it.

Let's look at a very basic fixed size tutor and see what is involved in writing such a tutor. Here is the most basic tutor you could build:

{{{
<html>
<head>
<link rel="stylesheet" href="http://ctat.pact.cs.cmu.edu/html5releases/latest/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://ctat.pact.cs.cmu.edu/html5releases/latest/ctat.min.js"></script>

<script>
    var tutorConfiguration = CTATGlobalFunctions.generateDefaultConfiguration ();
	
    CTATGlobalFunctions.setTutorWidth (tutorConfiguration,800);
    CTATGlobalFunctions.setTutorHeight (tutorConfiguration,600);
    CTATGlobalFunctions.setCenterTutor (tutorConfiguration,true);
    CTATGlobalFunctions.setTutorValue (tutorConfiguration,'question_file','ctat-manual-tutor-creation-example-01.brd');
	
    $(function() 
    {
        initTutor(tutorConfiguration);
    });
</script>
</head>
<body>

<div id="container" style="margin: 0px; padding: 0px; text-align:center; border: 1px solid black;">
	<div id="done-button" class="CTATDoneButton" style="position: absolute; top:0; left: 0; right: 0; bottom: 0; margin: auto;"></div>
</div>

</body>
</html>

}}}

If you save the above HTML in a file and open that file in a browser, you should see the following page with a single centered Done button. This is what could be thought of as the most minimal tutor that could be built. Please note that we use some CSS to have the Done button centered in the interface. You might want to use a different way of laying out your components.

[[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcWFJyNlM1SzFhTjg,375px)]]

Remember that so far we have been building a tutor using a fixed absolute layout. This might not be the best way to design your tutor but it works well for tutors that were designed from a rigid layout as provided by paper and pencil test results. Below is a more complete example of a fixed position tutor with a Done button, Hint button and Hint window:

{{{
<html>
<head>
<link rel="stylesheet" href="http://ctat.pact.cs.cmu.edu/html5releases/latest/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://ctat.pact.cs.cmu.edu/html5releases/latest/ctat.min.js"></script>

<script>
    var tutorConfiguration = CTATGlobalFunctions.generateDefaultConfiguration ();
	
    CTATGlobalFunctions.setTutorWidth (tutorConfiguration,550);
    CTATGlobalFunctions.setTutorHeight (tutorConfiguration,450);
    CTATGlobalFunctions.setCenterTutor (tutorConfiguration,true);
    CTATGlobalFunctions.setTutorValue (tutorConfiguration,'question_file','ctat-manual-tutor-creation-example-01.brd');
	
    $(function() 
    {
        initTutor(tutorConfiguration);
    });
</script>
</head>
<body>

<div id="container" style="margin: 0px; padding: 0px; text-align:center; border: 1px solid black;">
	<div id="done-button" class="CTATDoneButton" style="position: absolute; top:300; left: 425;"></div>
	<div id="hint-button" class="CTATHintButton" style="position: absolute; top:380; left: 425;"></div>
	<div id="HintWindow" class="CTATHintWindow" style="position: absolute; top:300; left: 5; width: 400px; height: 145px;"></div>	
</div>

</body>
</html>
}}}

If you cut and paste the above tutor HTML into an .html file and open that file with your favorite browser you should see the tutor shown below:

[[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYccklRODVsMnZEc0E,375px)]]

You can also mix and match fixed sized tutors with dynamic tutors, documented further down in a separate section. All of our components honor any CSS width and height parameters set in HTML. For example you can create a fixed sized tutor, but within the tutor area you can keep things scalable to fit the tutor size. Take a look at the code below, which demonstrates how you can setup a control panel in the bottom of your tutor using a table:

{{{
<html>
<head>
<link rel="stylesheet" href="http://augustus.pslc.cs.cmu.edu/html5/css/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://augustus.pslc.cs.cmu.edu/html5/ctatjslib/ctat-tracer.min.js"></script>

<script>
    var tutorConfiguration = CTATGlobalFunctions.generateDefaultConfiguration ();
	 
    CTATGlobalFunctions.setTutorWidth (tutorConfiguration,550);
    CTATGlobalFunctions.setTutorHeight (tutorConfiguration,450);
    CTATGlobalFunctions.setCenterTutor (tutorConfiguration,true);
    CTATGlobalFunctions.setTutorValue (tutorConfiguration,'question_file','ctat-manual-tutor-creation-example-01.brd');
	
    $(function() 
    {
        initTutor(tutorConfiguration);
    });
</script>
</head>
<body>

<div id="container" style="display: table; width:550; height:450px; border: 1px solid black; border-spacing: 2px;">
<div style="display: table-row; height:100%;">
Main Component Area
</div>
<div style="display: table-row; height: 125px;">
  <div style="display: table-cell; border: 0px solid black; vertical-align: middle;">
	<div id="HintWindow" class="CTATHintWindow" style="width: 100%; height: 100%"></div>	
  </div>
  <div style="display: table-cell; width: 60px;">
    <div style="border: 0px solid black; margin-bottom: 2px;">
		<div id="hint-button" class="CTATHintButton"></div>
    </div>
    <div style="border: 0px solid black;">
		<div id="done-button" class="CTATDoneButton"></div>	
    </div>
  </div>
</div> 
</div>

</body>
</html>
}}}

As you can see from the screenshot below you end up with an optimal layout giving you the maximum area in the top center to place any problem specific components.

[[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM3ZiUGsydzVTUnc,375px)]]

= Manually Creating a Fraction Tutor Step by Step =

This is how to create a basic CTAT Tutor using HTML.

1. Start a .html document.
1. Include the following:
  1. required external libraries: jQuery:
{{{
<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
}}}
  1. A link to our CSS file:
{{{
<link rel="stylesheet" href="http://ctat.pact.cs.cmu.edu/html5releases/latest/CTAT.css"/>
}}}
  1. A link to our JS library: (ctat.min.js is the result of 'grunt ctat' and includes everything)
{{{
<script src="http://ctat.pact.cs.cmu.edu/html5releases/latest/ctat.min.js"></script>
}}}
  1. For a stand alone html tutor, follow the Javascript example below. This is the minimum you need to get a tutor started. You can either use the JQuery usage shown here or place the initTutor call in an onLoad.
{{{
<script>
    var tutorConfiguration = CTATGlobalFunctions.generateDefaultConfiguration ();

    CTATGlobalFunctions.setTutorWidth (tutorConfiguration,800);
    CTATGlobalFunctions.setTutorHeight (tutorConfiguration,600);

    $(function(tutorConfiguration ) {
        initTutor();
    });
</script>
}}}
  1. Somewhere in the <body>, there will need to be a container <div> like this:
    {{{
    <div id="container" style="visibility: hidden; position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 400;">
    </div>
    }}} 
    The CTAT code will automatically add a canvas inside the container div for drawing purposes. If the author so desires this
    canvas can be specified manually and will be used by the tutor as long as the id is set to "main-canvas"
    {{{
    <div id="container" style="visibility: hiddedn; position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 400;">
      <canvas id="main-canvas" width="800" height="700">Your browser does not support CTAT. Please update or use another browser.</canvas>
    </div>
    }}}

1. Adding CTAT components:

  1. Add a <div> component with a unique id and one of our component name in the class list. For example:

{{{
<div id="my_button" class="CTATButton">My Button</div>
}}}
  1. Component parameters can be changed with additional attributes on the div with a data-ctat- prefix.  For example to make #my_button untutored:
{{{
<div id="my_button" class="CTATButton" data-ctat-tutor="false">My Button</div>
}}}
    * Supported parameters:
      * data-ctat-tutor="true|false"
      * data-ctat-show-feedback="true|false"
      * data-ctat-disable-on-correct="true|false"
      * data-ctat-show-hint-highlight="true|false"
  1. Changing look:
    1. positioning can be handled in the style parameter of defining <div>
{{{
<div id="my_button" class="CTATButton" style="margin:5px; display: inline-block;">My Button</div>
}}}
    1. Look and feel parameters should be set using css.  For example:
{{{
<style type="text/css">
.CTATRadioButton { width: auto; }
#my_button { background-color: pink; }
</style>
}}}
1. Do not forget to add a hint button and a hint window, for example something like the following:
{{{
<div id="hint-box" style="height: 157px; padding: 5px;">
  <div id="hint-button" class="CTATHintButton" style="margin: 0 5px 5px 5px; display: inline-block"></div>
  <div id="HintWindow" class="CTATHintWindow" style="display: inline-block; width: 400px;"></div>
</div>
}}}
1. A Done button should also be included in most tutors:
{{{
<div id="done-button" class="CTATDoneButton"></div>
}}}

= Component Specific Notes =

== Parameters of all tutorable components ==

* '''Show Hint Highlight''', Whether or not the component becomes highlighted when a hint is displayed that corresponds to the component 

* '''Tutor Component''', Options are Tutor, Tutor but no visual feedback, or Do not tutor. With Tutor, a component is both highlighted or its text turns red or green after the student interacts with it. When set to Tutor but no visual feedback, the interactions cause tutoring to occur within CTAT, but no visual feedback appears in Flash. The component lock, however, on a correct attempt, and hint requests concerning that component will appear. With Do not tutor, the component acts as if it were a standard Flash component: interacting with the component does not trigger example-tracing to occur within CTAT, nor does it show visual feedback or lock.

* '''Disable on Correct''', Controls whether or not the component will lock after a correct attempt. Note that this parameter will override the setting in the behavior graph Lock Widgets on Correct Action. Both default to true. If a behavior graph is set to suppress feedback, the component will never lock regardless of this parameter's setting. 

== Parameters of all components with visible text ==

* Font Bold
* Font Face
* Font Italic
* Font Size
* Font Underlined
* Text Align, Options are Left, Right, Center, and Justified 
* Text Color

== Parameters of all text input components ==

* Background Color
* Disabled Background Color
* Disabled Text Color

== Standard Components ==

* Audio Button

	[[Image(http://ctat.pact.cs.cmu.edu/images/commaudiobutton-as3.png)]]

* Button

	[[Image(http://ctat.pact.cs.cmu.edu/images/commbutton-as3.png)]]

* Drag N Drop

* Done Button

	[[Image(http://ctat.pact.cs.cmu.edu/images/commdonebutton-as3.png)]]

* Grouping Component

* Hint Button

	[[Image(http://ctat.pact.cs.cmu.edu/images/commhintbutton-as3.png)]]

* Hint Window

	[[Image(http://ctat.pact.cs.cmu.edu/images/commhintwindow-as3.png)]]

* Number Line

	[[Image(http://ctat.pact.cs.cmu.edu/images/commnumberline-as3.png)]]

* ScrollPane Component

* Skill Window

	[[Image(http://ctat.pact.cs.cmu.edu/images/commskillwindow-as3.png)]]

* Table

	[[Image(http://ctat.pact.cs.cmu.edu/images/commtable-as3.png)]]

* TextArea

	[[Image(http://ctat.pact.cs.cmu.edu/images/commtextarea-as3.png)]]

* TextInput

	[[Image(http://ctat.pact.cs.cmu.edu/images/commtextinput-as3.png)]]

* Video

	[[Image(http://ctat.pact.cs.cmu.edu/images/commvideo-as3.png)]]

* Image Buttons

	<div id="ibutton" class="CTATButton" style="margin:5px; display:inline-block;" data-ctat-tutor="false">
	  <img src="skindata/CTAT-icon.svg"/>
	</div>

* Check Boxes and Radio Buttons

	[[Image(http://ctat.pact.cs.cmu.edu/images/commcheckbox-as3.png)]]

	By default all CTATCheckBoxes will be in ''checkBoxGroup'' and all CTATRadioButtons will be in ''radioButtonGroup''.  To change the group, set the '''name''' attribute of the defining <div>.  For example:
	{{{
	<div>RadioButtons:
	  <div id="rb1" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Nope</div>
	  <div id="rb2" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Yes</div>
	  <div id="rb3" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Never</div>
	</div>
	}}}

	It is a really good idea to set the ''name'' attribute as it is used as the Selection in the SAI.

* Combo Box

	[[Image(http://ctat.pact.cs.cmu.edu/images/commcombobox-as3.png)]]

	Use the <option> tag to list options.
	{{{
	<div id="combo" class="CTATComboBox" style="margin:5px; display: inline-block;">
	  <option>----</option>
	  <option>select</option>
	  <option>do not select</option>
	</div>
	}}}

* Fraction Bar and Pie Chart

	[[Image(http://ctat.pact.cs.cmu.edu/images/commfractionbar-as3.png)]]

	[[Image(http://ctat.pact.cs.cmu.edu/images/commpiechart-as3.png)]]

	To set the initial value of these components use the '''data-ctat-value''' attribute:
	{{{
	<div id="fb" class="CTATFractionBar" data-ctat-value="1/3+1/3+(0*1/3)" style="margin:5px; display: inline-block;"></div>
	}}}

* Submit Button

	[[Image(http://ctat.pact.cs.cmu.edu/images/commsubmitimagebutton-as3.png)]]

	Use '''data-ctat-target''' attribute to specify what it is submitting:
	{{{
	<div id="fb_submit" class="CTATSubmitButton" data-ctat-target="fb" style="display:inline-block;">Submit Fraction Bar</div>
	}}}

	In the case of grouped check/radio buttons, use the '''name'''.

* Jumble

	[[Image(http://ctat.pact.cs.cmu.edu/images/commjumble-as3.png)]]

	Note: this component is still in development as the interaction in HTML is a bit different than in Flash.

	Simply add child <div>'s to be arranged:

	{{{
	<div id="jumble" class="CTATJumble" style="margin:5px; display: inline-block;">
	  <div>a</div>
	  <div>brown</div>
	  <div>quick</div>
	  <div>fox</div>
	</div>
	}}}

= Working With Logging =

If you are building tutors you most likely want to be able to find out how well your students are doing. CTAT tutors are equipped with a logging module that can transcribe all user interaction to a logging service such as [https://pslcdatashop.web.cmu.edu/ DataShop]. There are various way this can be accomplished. By default the tutor starts a copy of the Logging Library which will try to contact a log service url (if provided). Most if not all user interaction can be logged automatically using this mechanism and the author doesn't need to intervene other than to configure the tutor with some basic information as to the context of a specific problem, class, school, etc. 

{{{
<html>
<head>
<link rel="stylesheet" href="http://augustus.pslc.cs.cmu.edu/html5/css/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://augustus.pslc.cs.cmu.edu/html5/ctatjslib/ctat-tracer.min.js"></script>

<script>
    var tutorConfiguration = CTATGlobalFunctions.generateDefaultConfiguration ();
	
    CTATGlobalFunctions.setTutorWidth (tutorConfiguration,550);
    CTATGlobalFunctions.setTutorHeight (tutorConfiguration,450);
    CTATGlobalFunctions.setCenterTutor (tutorConfiguration,true);
    CTATGlobalFunctions.setTutorValue (tutorConfiguration,'question_file','ctat-manual-tutor-creation-example-01.brd');
	
    var loggingLibrary=CTATGlobalFunctions.getLoggingLibrary ();
    loggingLibrary.setLoggingURL ("https://pslc-qa.andrew.cmu.edu/log/server");
    loggingLibrary.setLogClassName ("22-512");
    loggingLibrary.setInstructor ("Miss Wormwood");
    loggingLibrary.setSchool ("CMU");
    loggingLibrary.setPeriod ("1st");
    loggingLibrary.setDescription ("CTAT Logging Test");
    loggingLibrary.setUserID ("calvin");
    loggingLibrary.setProblemName ("AHardFractionsProblem");
    loggingLibrary.setUseSessionLog (true);
    loggingLibrary.setDatasetName ("HTML5LoggingTest");
    loggingLibrary.setDatasetLevelName ("Unit1");
    loggingLibrary.setDatasetLevelType ("unit");
	
    $(function() 
    {
        initTutor(tutorConfiguration);
    });
</script>
</head>
<body>

<div id="container" style="display: table; width:550; height:450px; border: 1px solid black; border-spacing: 2px;">
<div style="display: table-row; height:100%;">
Main Component Area
</div>
<div style="display: table-row; height: 125px;">
  <div style="display: table-cell; border: 0px solid black; vertical-align: middle;">
	<div id="HintWindow" class="CTATHintWindow" style="width: 100%; height: 100%"></div>	
  </div>
  <div style="display: table-cell; width: 60px;">
    <div style="border: 0px solid black; margin-bottom: 2px;">
		<div id="hint-button" class="CTATHintButton"></div>
    </div>
    <div style="border: 0px solid black;">
		<div id="done-button" class="CTATDoneButton"></div>	
    </div>
  </div>
</div> 
</div>

</body>
</html>
}}}

Authors can also manually call the logging library embedded in the tutor and add custom events to be logged. For more information on how to manually drive the logging library please consult the [http://pact-cvs.pact.cs.cmu.edu:8052/trac-ctat/wiki/Logging%20and%20Standalone%20JavaScript%20Logging%20Library Logging Documentation] page.

= Deploying Your Tutor =

When providing your tutor to one of the many existing Learner Management Systems (LMSs), you will be providing the exact same page as you've created before with a few small changes so that your page can run regardless of the deployment system. The biggest change is the replacement of ctat.min.js with ctatloader.js as can be seen in the example below. 

Another difference is the usage of the function ctatOnload () instead of either a regular onLoad or any JQuery equivalent. Please do not use a body onload or any of the JQuery convenience functions. Our loader needs to perform various steps before we can guarantee the full tutor environment is available and ready to run. The only place we can guarantee that is if the author creates a ctatOnload function in which all the regular tutor operations are placed. 

Finally, please notice how we do not make a configuration call to set the name of the BRD or any other configuration like logging options. The ctatloader in collaboration with the specific deployment environment will take care of all these steps.

See below for a basic example:

{{{
<html>
<head>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://ctat.pact.cs.cmu.edu/html5releases/latest/ctatloader.js"></script>

<script>	
    function ctatOnload ()
    {
        var tutorConfiguration = CTATGlobalFunctions.generateDefaultConfiguration ();
	
        CTATGlobalFunctions.setTutorWidth (tutorConfiguration,550);
        CTATGlobalFunctions.setTutorHeight (tutorConfiguration,450);
        CTATGlobalFunctions.setCenterTutor (tutorConfiguration,true);

        initTutor(tutorConfiguration);
    });
</script>
</head>
<body>

<div id="container" style="margin: 0px; padding: 0px; text-align:center; border: 1px solid black;">
	<div id="done-button" class="CTATDoneButton" style="position: absolute; top:300; left: 425;"></div>
	<div id="hint-button" class="CTATHintButton" style="position: absolute; top:380; left: 425;"></div>
	<div id="HintWindow" class="CTATHintWindow" style="position: absolute; top:300; left: 5; width: 400px; height: 145px;"></div>	
</div>

</body>
</html>
}}}

== SCORM

== TutorShop

== LTI

== OLI

Integration with OLI can be quite elaborate if you start from a fresh new curriculum. The documentation for this process is therefore quite substantial and we provide a full version in its own location. Please click [http://pact-cvs.pact.cs.cmu.edu:8052/trac-ctat/wiki/OLI Here] to navigate to the OLI deployment documentation.

== (OpenEdX) XBlock

== Blackboard

= Advanced Topics =

== Dynamic Interfaces ==

Steps in a behavior graph can be either student-performed (steps the student should perform) or tool-performed (steps that the tutor itself should perform). While a student-performed step specifies behavior the student should perform while using the tutor, a tool-performed step specifies an action that the tutor software will perform on the interface. Tool-performed steps are therefore powerful links that can be used to complete problem-solving steps, make changes to the student interface such as hiding or showing a widget, or perform other actions that you specify.

[[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcRHViMGdFUXBrS0k,500px)]]

By default, demonstrated steps are stored in the behavior graph as correct steps that a student should perform when using the tutor. Steps such as these have an actor of student; that is, they are performed by the student. For steps where the tutor performs the step, the actor is the tool itself—a tool-performed action.

=== To specify a tool-performed action ===

* Create a new link (optional) - while in Demonstrate mode, demonstrate a step in the student interface. For steps that cannot be demonstrated (e.g., hiding an interface widget), create a blank step in the graph by right-clicking a node in the graph and choosing Add Blank Step.

* Right-click (Windows) or Control+Click (Mac) on the action label of the link in the graph for which you'd like to specify a tool-performed action

* Select Edit Student Input Matching

* To the right of Actor, select Tutor

[[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM1hubnp0aHFrQVk,475px)]]

'''Note:''' Tool-performed actions can only be specified for links where the matching type is Exact Match.

=== Timing of tool-performed actions ===

A tool-performed action link in a graph is activated by the tutor whenever the state before the tool-performed link becomes the current state. In an ordered group of links, this process is intuitive: when the state preceding the tool-performed action link becomes the current state, the tool-performed action link is then activated. Slightly less intuitive is that this criterion—that a state with a single outgoing tutor-performed action link becomes the current state—applies for unordered groups of links as well

=== Often used TPAs ===

Each component supports a number of specific function calls but all components support a common set of calls. Below is the total list of common methods and their arguments:

* '''SetVisible''' ()
   * Argument
     * <String> true/false
   * Description, Show or hide the widget named by the selection
* '''lock''' ()
   * Argument
     * none
   * Description, Disable a component for input. This is reversible by calling unlock.
* '''unlock''' ()
   * Argument
     * none
   * Description, Enable a component for input. This is reversible by calling lock.
* '''highlight''' ()
   * Argument
     * none
   * Description, Show a yellow glowing highlight halo around the component. This is the same method as used by the tutoring engine to show to a user that a certain step should be taken. 	
* '''unhighlight''' ()
   * Argument
     * none
   * Description, Remove a previously set highlight glow.

You can use the TPA methodology to simulate a remote procedure call. In other words you can call your own functions
directly from the graph. In order to do so create a new empty link in the graph and open the matcher window for
that link. For the Selection enter "root", the Action can be any function name you want to create in JavaScript and
the Input field can hold any string you want to send over to your interface. Make sure that at the bottom of the
matcher dialog window you set the Actor to Tutor (unevaluated). You can see the matcher configuration we've used
for the corresponding JavaScript example below:

[[Image(https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM1hubnp0aHFrQVk,475px)]]

{{{
<html>
<head>
<link rel="stylesheet" href="http://ctat.pact.cs.cmu.edu/html5releases/latest/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://ctat.pact.cs.cmu.edu/html5releases/latest/ctat.min.js"></script>

<script>
    var tutorConfiguration = CTATGlobalFunctions.generateDefaultConfiguration ();
	
    CTATGlobalFunctions.setTutorWidth (tutorConfiguration,800);
    CTATGlobalFunctions.setTutorHeight (tutorConfiguration,600);
    CTATGlobalFunctions.setCenterTutor (tutorConfiguration,true);
    CTATGlobalFunctions.setTutorValue (tutorConfiguration,'question_file','ctat-manual-tutor-creation-example-01.brd');
	
    $(function() 
    {
        initTutor(tutorConfiguration);
    });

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

== Creating a tutor using only Javascript ==

We've seen various cases where authors could not use a single standardized html page to represent a range of tutors. For example you might want to provide a SCORM package for a chemistry tutor consisting of one page that displays different problems depending on where students are in their class. Or perhaps you are creating an XBlock where one XBlock represents a whole range of tutors but you have only one student page to work work. Or perhaps there might be situations where a page is so dynamic that the only viable option is to use pure Javascript to construct the tutor.

The basic page template does not change much and should probably look like this:

{{{
<html>
<head>
<link rel="stylesheet" href="http://augustus.pslc.cs.cmu.edu/html5/css/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://augustus.pslc.cs.cmu.edu/html5/ctatjslib/ctat-tracer.min.js"></script>

<script>
    var tutorConfiguration = CTATGlobalFunctions.generateDefaultConfiguration ();
	 
    CTATGlobalFunctions.setTutorWidth (tutorConfiguration,550);
    CTATGlobalFunctions.setTutorHeight (tutorConfiguration,450);
    CTATGlobalFunctions.setCenterTutor (tutorConfiguration,true);
    CTATGlobalFunctions.setTutorValue (tutorConfiguration,'question_file','ctat-manual-tutor-creation-example-01.brd');
	
	$(document).ready(function() 
	{
		console.log ("ready ()");

			initTutor(tutorConfiguration);
	});
</script>
</head>
<body>

<div id="container" style="display: table; width:550; height:450px; border: 1px solid black; border-spacing: 2px;">

</div>

</body>
</html>
}}}

== CORS Headers ==

At some point you might want to enable CORS headers in your Apache installation. This ensures that your tutors can load assets from your webserver no matter where you deployment. For more information on how to enable this feature, please see the official [http://www.w3.org/wiki/CORS_Enabled#For_Apache CORS] documentation for Apache and other servers.

[https://en.wikipedia.org/wiki/Cross-origin_resource_sharing From Wikipedia]:

Cross-origin resource sharing (CORS) is a mechanism that allows restricted resources (e.g. fonts) on a web page to be requested from another domain outside the domain from which the resource originated.

A web page may freely embed images, stylesheets, scripts, iframes, videos and some plugin content (such as Adobe Flash) from any other domain. However embedded web fonts and AJAX (XMLHttpRequest) requests have traditionally been limited to accessing the same domain as the parent web page (as per the same-origin security policy). "Cross-domain" AJAX requests are forbidden by default because of their ability to perform advanced requests (POST, PUT, DELETE and other types of HTTP requests, along with specifying custom HTTP headers) that introduce many cross-site scripting security issues.

CORS defines a way in which a browser and server can interact to safely determine whether or not to allow the cross-origin request. It allows for more freedom and functionality than purely same-origin requests, but is more secure than simply allowing all cross-origin requests. It is a recommended standard of the W3C.

== Adding Internationalization Support ==

We provide a means for authors and LMS developers to add support for alternative languages. Currently we provide a means for users to override the static text each tutor uses. In order to override these static strings all an author has to do is include a Javascript file or JavaScript block as such:

{{{
var CTATLangagePack = 
{
	"HORIZONTAL" : "LR", // Accepted values are: LR, RL
	"VERTICAL" : "TB",	// Accepted values are TB, BT
	"LOADING" : "Please wait while the tutor is being loaded",
	"NEXTPROBLEM" : "Retrieving the Next Problem...",
	"TUTORDISCONNECTED" : "The tutor has disconnected. Please refresh the page.",
	"OUTOFORDER" : "You need to do other steps first, before doing the step you just worked on. You might request a hint for more help.",
	"DONE" : "Done",
	"HINT" : "Hint",
	"NEXT" : "Next",
	"PREVIOUS": "Previous"
};
}}}

Please make sure this is added before the link tag that loads the ctat.min.js library. For example, this would be a proper way to include such a language pack file:

{{{
<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://yourwebsite.com/german.language.js"></script>
<script src="http://ctat.pact.cs.cmu.edu/html5releases/latest/ctat.min.js"></script>

}}}

== Problem to Problem Navigation ==

Our API allows you to assign what we call a 'done processor'. It's a function that gets 
called when the problem is finished. We consider a problem finished when the student
has clicked and traversed the done step successfully. Of course this can be quite 
subtle since the graph or the cognitive model might operate in suppressed feedback
mode. In those cases please consult our documentation on graph behavior. For most
cases however the meaning of 'done' and complete is pretty straightforward.

Assign a done processing function like this:

{{{
function myDoneFunction (aSummary)
{ 
   // Inspect the problem summary 'aSummary' xml in case
   // you need to get more information about how well the student
   // did

     document.location.href = "nextPage.html";
}

commShell.assignDoneProcessor ("myDoneFunction");
}}}


Normally the tutor will be configured by the ctatloader.js file to work directly with
the API of the LMS it runs in. In those cases you do not have to worry about how to
go to the next problem or how to finish a sequence of problems. Use the code above
only for those cases where you want to have full control as to what the tutor does
when the student finished. 

Your function will be called with a String argument called aSummary, which contains
a block of XML the LMS or any other system needs to know the full state of the
student within the context of the problem he or she just finished. It might also
contain information of previously finished problems.

Example Problem Summary

{{{
<ProblemSummary ProblemName="birthday" CompletionStatus="complete" Correct="22" UniqueCorrect="22" UniqueCorrectUnassisted="22" Hints="0" UniqueHints="0" HintsOnly="0" Errors="0" UniqueErrors="0" ErrorsOnly="0" UniqueSteps="22" TimeElapsed="77450">
  <Skills>
    <Skill name="Choose_operation" category="Decimal-Addition-and-Subtraction" description="Choose operation" label="Choose operation" opportunityCount="1" pGuess="0.2" pKnown="0.68" pLearn="0.2" pSlip="0.1" />
    <Skill name="Enter_addends" category="Decimal-Addition-and-Subtraction" description="Enter addends" label="Enter addends" opportunityCount="9" pGuess="0.2" pKnown="0.9999995" pLearn="0.2" pSlip="0.1" />
    <Skill name="Enter_decimal_point" category="Decimal-Addition-and-Subtraction" description="Enter decimal point" label="Enter decimal point" opportunityCount="3" pGuess="0.2" pKnown="0.9856923" pLearn="0.2" pSlip="0.1" />
    <Skill name="Sub_column_with_borrow" category="Decimal-Addition-and-Subtraction" description="Sub column with borrow" label="Sub column with borrow" opportunityCount="4" pGuess="0.2" pKnown="0.99742776" pLearn="0.2" pSlip="0.1" />
    <Skill name="Sub_column_with_no_borrow" category="Decimal-Addition-and-Subtraction" description="Sub column with no borrow" label="Sub column with no borrow" opportunityCount="4" pGuess="0.2" pKnown="0.99742776" pLearn="0.2" pSlip="0.1" />
  </Skills>
</ProblemSummary>
}}}

The meaning of the ProblemSummary attributes and skill elements are described in more detail [ProblemSummary here]. The Skills list has the same format as in the flashvars, but contains values updated after the student interaction with the tutor.

The '''problem_state''' parameter is an XML structure containing a number of '''message''' elements which describe the current state of the tutor. The LMS doesn't need to know or interpret the structure in any way, it only needs to store it in some place, so it can send it back to the tutor on request.

== Using a Tutoring Service ==

= API =

== Global ==

* '''initTutor''' ()
   * Arguments 
     * <Object> Configuration object created with generateDefaultConfiguration
     * <String> id of the tutor canvas, defaults to 'container' (Optional)
     * <String> id of an html5 canvas, managed by the tutor and scaled to tutor area for backdrop drawing (Optional)
   * Returns
     * None
   * Description

* '''centerTutorContainer''' ()
   * Arguments 
     * None
   * Returns
     * None
   * Description If you're using an absolute layout, in other words a fixed size tutor, then you can call this function to center the tutor on the page if the page has been resized. This function is called by default when the tutor starts

== CTATCommShell (class) Manually Grading and Processing Feedback ==

All of the functions in this sections are methods in the CTATCommShell class and can be accessed through the global object commShell. So for example the first function below would be called as: 

{{{
commShell.gradeSAI ("button1","ButtonPressed","-1");
}}}

* '''gradeSAI''' ()
   * Arguments 
     * <String> Selection
     * <String> Action
     * <String> Input
   * Returns
     * None
   * Description

* '''showFeedback''' ()
   * Arguments 
     * <String> Show this text or string in the hint window if available or any other component that has indicated it can handle feedback
   * Returns
     * None
   * Description


* '''assignFeedbackHandler''' ()
   * Arguments 
     * <Object> processing function
   * Returns
     * None
   * Description

* '''assignGradingHandler''' ()
   * Arguments 
     * <Function> (String,CTATMessage), processing function, a function that will be called with two arguments: String: either CORRECT or INCORRECT and an object of type CTATMessage, which can be used to find out which component the grading result is meant for, what the feedback is and any suggested alternative steps in case of an INCORRECT. Please see the API documentation for CTATMessage for more information.
   * Returns
     * None
   * Description, use this method to provide CTAT with a means to give you feedback on any custom components (divs, html widgets, etc) with respect to grading. This method is the processor called by the CommShell on processing the return result of gradeSAI. '''Note''': this method differens from assignAnonymousGradingProcessor in that the CommShell will not called the assigned grading handler if assignAnonymousGradingProcessor has assigned a global grading override function.

* '''assignAnonymousGradingProcessor''' ()
   * Arguments 
     * <Function> (String,CTATMessage), processing function, a function that will be called with two arguments: String: either CORRECT or INCORRECT and an object of type CTATMessage, which can be used to find out which component the grading result is meant for, what the feedback is and any suggested alternative steps in case of an INCORRECT. Please see the API documentation for CTATMessage for more information.
   * Returns
     * None
   * Description, use this method to provide CTAT with a means to give you feedback on any custom components (divs, html widgets, etc) with respect to grading. This method is the processor called by the CommShell on processing the return result of gradeSAI. '''Note''': if you assign a handler using this method than only this will be when receiving grading results.

* '''assignDoneProcessor ''' ()
   * Arguments 
     * <Function> (String), processing function, a function that will be called when the tutor has determined the student has successfully completed the problem. See more elaborate documentation above
   * Returns
     * None
   * Description, see above

== CTATShellTools (class) ==

* '''findComponent''' ()
   * Arguments 
     * <String> aName
     * <String> aCompName
   * Returns
     * '''Object'''  Returns a pointer to a object of type CTATComponent
   * Description, aCompName is only needed for component groups such as radio buttons. We only get the name of the component group, which is only half useful. The actual component name is also needed.

* '''findComponentByClass''' ()
   * Arguments 
     * <String> aClass, the name of a class you want to get. 
   * Returns
     * '''Object''' Returns a pointer to a object of type CTATComponent
   * Description, 

== CTATGlobalFunctions (class) ==

We've collected most globally used tutor specific functions in one class. Please note that these are not utility or shell functions, for those please consult the API documentation of CTATUtils and CTATShellTools respectively. Using this class is very straightforward:

{{{
var globalAccess=new CTATGlobalFunctions ();
globalAccess.generateDefaultConfiguration ();
}}}

You can see how we use the class in all the example tutors above.

* '''generateDefaultConfiguration''' ()
   * Arguments 
     * None
   * Returns
     * '''Object''' Returns a configuration object containing configuration key,value pairs
   * Description
* '''setTutorWidth''' ()
   * Arguments 
     * <Object> Configuration object created with generateDefaultConfiguration
     * <Number> Tutor width in pixels
   * Returns
     * None
   * Description
* '''setTutorHeight''' ()
   * Arguments 
     * <Object> Configuration object created with generateDefaultConfiguration
     * <Number> Tutor width in pixels
   * Returns
     * None
   * Description
* '''setTutorDimensions''' ()
   * Arguments 
     * <Object> Configuration object created with generateDefaultConfiguration
     * <Number> Tutor width in pixels
     * <Number> Tutor height in pixels
   * Returns
     * None
   * Description

== CTATMessage (class) ==

== CTATSAI (class) ==
