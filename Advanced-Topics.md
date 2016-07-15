#Advanced Topics
* [Dynamic Interfaces](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics/_edit#dynamic-interfaces)
* [CORS Headers](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics/_edit#cors-headers)
* [Adding Internationalization Support](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics/_edit#adding-internationalization-support)
* [Problem to Problem Navigation](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics/_edit#problem-to-problem-navigation)
* [Using a Tutoring Service](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics/_edit#using-a-tutoring-service)
* [Tutor Configuration](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics/_edit#tutor-configuration)
* [Embedding a BRD File](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics/_edit#embedding-a-brd-file)
* [Dynamically Creating CTAT Components](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics/_edit#dynamically-generating-ctatcomponents)

##Dynamic Interfaces

Steps in a behavior graph can be either student-performed (steps the student should perform) or tutor-performed (steps that the tutor itself should perform). While a student-performed step specifies behavior the student should perform while using the tutor, a tutor-performed step specifies an action that the tutor software will perform on the interface. Tutor-performed steps are therefore powerful links that can be used to complete problem-solving steps, make changes to the student interface such as hiding or showing a widget, or perform other actions that you specify.

![Image](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcRHViMGdFUXBrS0k)

By default, demonstrated steps are stored in the behavior graph as correct steps that a student should perform when using the tutor. Steps such as these have an actor of student; that is, they are performed by the student. For steps where the tutor performs the step, the actor is the tutor itself—a tutor-performed action.

### To specify a tutor-performed action

-   Create a new link (optional) - while in Demonstrate mode, demonstrate a step in the student interface. For steps that cannot be demonstrated (e.g., hiding an interface widget), create a blank step in the graph by right-clicking a node in the graph and choosing **Add Blank Step**.

-   Right-click (Windows) or Control+Click (Mac) on the action label of the link in the graph for which you'd like to specify a tutor-performed action.

-   Select **Edit Student Input Matching**

-   To the right of Actor, select **Tutor (unevaluated)**

![Image](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM1hubnp0aHFrQVk)

Note: A tutor-performed action (TPA) can be evaluated or unevaluated. An evaluated TPA is graded (as if the student performed the step), while an unevaluated TPA is not graded. Use unevaluated TPAs for steps that cannot be demonstrated, such as hiding, locking, and highlighting widgets.

### Timing of tutor-performed actions

A tutor-performed action can be state-triggered or link-triggered. This option can be set at the bottom of the Edit Student Input Matching dialog. If "On current state" is selected, the tutor-performed action link is activated when the state preceding it becomes the current state. If "On previous link" is selected, the tutor-performed action link is activated when the link preceding it is traversed.

### Often used TPAs

Each component supports a number of specific function calls but all components support a common set of calls. Below is the total list of common methods and their arguments:

-   **SetVisible** ()

   * **Argument**:  `<String>` true/false
   * **Description**: Show or hide the widget named by the selection

-   **lock** ()

   * **Argument**: none
   * **Description**: Disable a component for input. This is reversible by calling **unlock**.

-   **unlock** ()

   * **Argument**: none
   * **Description**: Enable a component for input. This is reversible by calling **lock**.

-   **highlight** ()

   * **Argument**: none
   * **Description**: Show a yellow glowing highlight halo around the component. This is the same method as used by the tutoring engine to show to a user that a certain step should be taken. 

-   **unhighlight** ()

   * **Argument**: none
   * **Description**: Remove a previously set highlight glow.

You can use the TPA methodology to simulate a remote procedure call. In other words you can call your own functions directly from the graph. In order to do so create a new empty link in the graph and open the matcher window for that link. For the Selection enter "root", the Action can be any function name you want to create in JavaScript and the Input field can hold any string you want to send over to your interface. Make sure that at the bottom of the matcher dialog window you set the Actor to Tutor (unevaluated). You can see the matcher configuration we've used for the corresponding JavaScript example below:

![Image](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM1hubnp0aHFrQVk)

```html
<html>
<head>
<link rel="stylesheet" href="http://cdn.ctat.cs.cmu.edu/releases/latest/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="https://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://cdn.ctat.cs.cmu.edu/releases/latest/ctat.min.js"></script>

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
```

##CORS Headers

At some point you might want to enable CORS headers in your Apache installation. This ensures that your tutors can load assets from your webserver no matter where you deployment. For more information on how to enable this feature, please see the official [CORS](http://www.w3.org/wiki/CORS_Enabled#For_Apache) documentation for Apache and other servers.

[From Wikipedia](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing):

Cross-origin resource sharing (CORS) is a mechanism that allows restricted resources (e.g. fonts) on a web page to be requested from another domain outside the domain from which the resource originated.

A web page may freely embed images, stylesheets, scripts, iframes, videos and some plugin content (such as Adobe Flash) from any other domain. However embedded web fonts and AJAX (XMLHttpRequest) requests have traditionally been limited to accessing the same domain as the parent web page (as per the same-origin security policy). "Cross-domain" AJAX requests are forbidden by default because of their ability to perform advanced requests (POST, PUT, DELETE and other types of HTTP requests, along with specifying custom HTTP headers) that introduce many cross-site scripting security issues.

CORS defines a way in which a browser and server can interact to safely determine whether or not to allow the cross-origin request. It allows for more freedom and functionality than purely same-origin requests, but is more secure than simply allowing all cross-origin requests. It is a recommended standard of the W3C.

##Adding Internationalization Support

We provide a means for authors and LMS developers to add support for alternative languages. Currently we provide a means for users to override the static text each tutor uses. In order to override these static strings all an author has to do is include a Javascript file or JavaScript block as such:

```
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
	"PREVIOUS" : "Previous",
	"HIGHLIGHTEDSTEP" : "Instead of the step you are working on, please work on the highlighted step.",
	"NOTDONE" : "I'm sorry, but you are not done yet. Please continue working."
};
```
Please make sure this is added before the link tag that loads the ctat.min.js library. For example, this would be a proper way to include such a language pack file:
```
<script src="https://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://yourwebsite.com/german.language.js"></script>
<script src="http://cdn.ctat.cs.cmu.edu/releases/latest/ctat.min.js"></script>
```

##Problem to Problem Navigation

Our API allows you to assign what we call a 'done processor'. It's a function that gets called when the problem is finished. We consider a problem finished when the student has clicked and traversed the done step successfully. Of course this can be quite subtle since the graph or the cognitive model might operate in suppressed feedback mode. In those cases please consult our documentation on graph behavior. For most cases however the meaning of 'done' and complete is pretty straightforward.

Assign a done processing function like this:
```
function myDoneFunction (aSummary)
{ 
   // Inspect the problem summary 'aSummary' xml in case
   // you need to get more information about how well the student
   // did

     document.location.href = "nextPage.html";
}

commShell.assignDoneProcessor ("myDoneFunction");
```

Normally the tutor will be configured by the ctatloader.js file to work directly with the API of the LMS it runs in. In those cases you do not have to worry about how to go to the next problem or how to finish a sequence of problems. Use the code above only for those cases where you want to have full control as to what the tutor does when the student finished.

Your function will be called with a String argument called aSummary, which contains a block of XML the LMS or any other system needs to know the full state of the student within the context of the problem he or she just finished. It might also contain information of previously finished problems.

Example Problem Summary
```
<ProblemSummary ProblemName="birthday" CompletionStatus="complete" Correct="22" UniqueCorrect="22" UniqueCorrectUnassisted="22" Hints="0" UniqueHints="0" HintsOnly="0" Errors="0" UniqueErrors="0" ErrorsOnly="0" UniqueSteps="22" TimeElapsed="77450">
  <Skills>
    <Skill name="Choose_operation" category="Decimal-Addition-and-Subtraction" description="Choose operation" label="Choose operation" opportunityCount="1" pGuess="0.2" pKnown="0.68" pLearn="0.2" pSlip="0.1" />
    <Skill name="Enter_addends" category="Decimal-Addition-and-Subtraction" description="Enter addends" label="Enter addends" opportunityCount="9" pGuess="0.2" pKnown="0.9999995" pLearn="0.2" pSlip="0.1" />
    <Skill name="Enter_decimal_point" category="Decimal-Addition-and-Subtraction" description="Enter decimal point" label="Enter decimal point" opportunityCount="3" pGuess="0.2" pKnown="0.9856923" pLearn="0.2" pSlip="0.1" />
    <Skill name="Sub_column_with_borrow" category="Decimal-Addition-and-Subtraction" description="Sub column with borrow" label="Sub column with borrow" opportunityCount="4" pGuess="0.2" pKnown="0.99742776" pLearn="0.2" pSlip="0.1" />
    <Skill name="Sub_column_with_no_borrow" category="Decimal-Addition-and-Subtraction" description="Sub column with no borrow" label="Sub column with no borrow" opportunityCount="4" pGuess="0.2" pKnown="0.99742776" pLearn="0.2" pSlip="0.1" />
  </Skills>
</ProblemSummary>
```

The meaning of the **ProblemSummary** attributes and skill elements are described in more detail [here](http://pact-cvs.pact.cs.cmu.edu:8052/trac-ctat/wiki/ProblemSummary). The Skills list has the same format as in the flashvars, but contains values updated after the student interaction with the tutor.

The **problem\_state** parameter is an XML structure containing a number of **message** elements which describe the current state of the tutor. The LMS doesn't need to know or interpret the structure in any way, it only needs to store it in some place, so it can send it back to the tutor on request.

##Using a Tutoring Service

Most users will prefer using what we call the onboard tracer, which is a javascript implementation of our original Java based tracer code. For some projects however you might choose to use the Java version, especially if you want to use a cognitive model written in Jess. The HTML5 tutors can use the Java tracer through a wrapper called the Tutoring Service. If you've installed CTAT from our release page you will have all the necessary tools to get started. Most importantly you will need:

-   A web accessible place to store your BRD file

-   A batch file that starts the Tutoring Service with the appropriate
    command line arguments. For example the following template starts a
    generic Tutoring Service (on Windows):
    ```
    java -DDebugCodes=tsltsp,tsltstp,collab -cp ".;..;lib\ctat.jar" edu.cmu.pact.TutoringService.LauncherServer -t 1499 -h 8081
    ```

Our Java code can work with both Flash and HTML5 tutors, which is why you see two port specifications. The one you will want to configure is the -h port, since that is what you will use in your Javascript tutor configuration.
```html
<html>
<head>
<link rel="stylesheet" href="http://cdn.ctat.cs.cmu.edu/releases/latest/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="https://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="http://cdn.ctat.cs.cmu.edu/releases/latest/ctat.min.js"></script>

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
```

##<a name="configuration"></a>Tutor Configuration

In the previous tutor examples and fragments you've seen how you can set some of the settings that determine how a tutor starts up and how it should behave. The relevant part in your page to do so would look like:
```javascript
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
```

You can configure the tutor by providing values for predefined configuration parameters. In the example above we use two of them to tell the tutor where the brd file is located and how the tutor should communicate with the example tracer code. There are many available configuration parameters you can use to test and run your tutor in your own webserver. Please be advised though that when you run via an LMS (such as Moodle, EdX, Blackboard, etc) it is the LMS that will overwrite the parameters as it sees fit. *Note that, in the following table, only those parameters marked with :small_orange_diamond: will not be overwritten by the LMS. All other parameters will be overwritten.*

In total we currently have the following configurable parameters available:

**Parameter Name** | **Default Value** |  **Description**   
------------------------ | -------------------- | --------------------- 
admit\_code | "ies" | Description
authenticity\_token | "none" | Description
auth\_token | "none" | A unique authorization token.
BehaviorRecorderMode|"AuthorTimeTutoring"|The mode of the Flash tutor. Possible values are: AuthorTime (for connecting to the Behavior Recorder) and AuthorTimeTutoring (for connecting to a Tutoring Service).
class\_name|""|Name of the class
curriculum\_service\_url|""|'[host]/process_problem_set/[parameters]' or '[host]/process_student_assignment/[parameters]'. Command that processes the problem summaries
dataset\_level\_name|""|**Required for logging.** Can specify multiple nested levels. Example: dataset_level_name1=Fractions dataset_level_type1=Unit
dataset\_level\_name1|'Unit1'|Description
dataset\_level\_type1|'unit'|Description
dataset\_level\_type|"ProblemSet"|**Required for logging.** Can specify multiple nested levels. Example: dataset_level_name2=FractionAddition dataset_level_type2=Section
dataset\_name|"FlashLoggingTest\_xxx"|**Required for logging.** Appears in DataShop as the name of the dataset
expire\_logout\_url|"none"|'[host]/admin/logout?type=expire'. Command that logs the user out on session expiration.
info|""|html containing the problem caption.
instructor\_name|"none"|Name of the instructor
instrumentation\_log|"off"|Debugging parameter. 'off', 'on' or 'verbose'
lcId|"none"|Description
Logging|"None"|'ClientToService', 'ClientToLogServer', 'ServiceToLogServer', 'ServiceToDisk', 'ServiceToDiskAndLogServer'
log\_service\_url|"<http://pslc-qa.andrew.cmu.edu/log/server>"|The URL of a web service for logging. **Required for ClientToLogServer logging.** The default value is the URL of the Pittsburgh Science of Learning Center (PSLC) QA logging server, which should be used for testing. When logging for a PSLC study, log to the LearnLab production machine: http://learnlab.web.cmu.edu/log/server
log\_to\_disk\_directory|'.'|The path name for the directory in which disk logging files will be stored. If the value is a relative path, it is relative to the value of the Projects dir preference at LauncherServer startup.
keyboard|'disabled'|Description
problem\_name|"xxx"|The name of the problem.
problem\_position|"none"|Description
problem\_started\_url|"none"|Description
problem\_state\_status|"empty"|'empty', 'complete', or 'incomplete'
question\_file|""|The path to the behavior graph to load. Can be a relative path (if the BRD is located on the same machine as the Tutoring Service), in which case the path is relative to the Tutoring Service, or a full URL—the BRD does not need to be located on the same machine running the Tutoring Service.
refresh\_session\_url|"none"|'[host]/admin/refresh_session'
remoteSocketPort|"80"|The port on which the Tutoring Service is listening.
remoteSocketURL|"<http://localhost>"|The host name of the machine running the Tutoring Service. If remoteSocketURL is not set in FlashVars, the tutor will use the property from the CommShell.
restore\_problem\_url|"none"|'[host]/restore_student_assignment/[parameters]'
reuse\_swf|"false"|'true' or 'false'. Should we reuse the SWF from problem to problem?
run\_problem\_url|"none"|'[host]/run_student_assignment/[parameters]' or '[host]/run_problem_set/[parameters]'. Command that starts the next tutor. Location from which to receive the next problem (as HTML) if the Flash SWF is not being reused.
school\_name|"none"|School where these data will be collected.
SessionLog|"true"|'true' or 'false'. Determines whether or not to send a session log message at the beginning of a session. If true, Flash should send the session log, not the LMS.
session\_id|"none"|Generated by the learner management system (LMS) and used in all log messages.
session\_timeout|"none"|number of seconds to wait before the session times out
skills|""|XML containing the set of skills of interest for the current tutor
source\_id|"PACT\_CTAT\_HTML5"|"PACT\_CTAT\_HTML5" or 'HTML5'FLASH\_PSEUDO\_TUTOR' or 'CTAT\_JAVA\_TUTOR'
student\_interface|"none"|current tutor's full .swf path. Used for loading assets given a relative path, and for reuse_swf.
student\_problem\_id|"none"|Description
study\_condition\_name|""|Name to identify the study condition; can specify multiple conditions that apply to these data (e.g., study_condition_name1=mycondition).
study\_condition\_type|""|Type of study condition; can specify multiple conditions that apply to these data.
study\_condition\_description|""|A description of the study condition; can specify multiple conditions that apply to these data.
study\_name|"Study1"|Description
target\_frame|"none"|name of html frame where tutor is runname of html frame where tutor is run
TutorShopDeliveryMethod|"sendandload"|Description
tutoring\_service\_communication|'javascript'|'socket', 'javascript', 'http', 'https', 'applet', 'websocket'
user\_guid|"qa-test"|Description
DeliverUsingOLI|false|If delivering the tutor outside of the OLI course delivery system, set this to false and specify values for the following parameters: user\_guid, session\_id, auth\_token, container\_id, source\_id and external\_object\_id. If DeliverUsingOLI is false, you are responsible for authentication and providing values for the above parameters.
ssl|"off"|Description
sui|""|Description
centerTutor|false|Description
previewMode|false|Description

##Embedding a BRD File

If necessary you can now include a BRD file directly into an html tutor page.

* Encode your BRD file using [this page](https://www.base64encode.org/), which will return an encoded
    string.
* Prepend the following string to the encoded BRD you created in the
    previous step: ```<data:file/brd;base64>```
* Configure the question\_file parameter with the complete string you
    just created, like so:
```
var myVars =
{
   question_file: "data:file/brd;base64,PD94bWwgdmVyc2lvb ...",
   tutoring_service_communication: "javascript"
};
```
##Dynamically Generating CTATComponents

The current assumption is that all of the CTAT components needed for your interface are already in the DOM when **initTutor()** is called. If you would like to generate components dynamically, for example, based on some other external specifications, then controlling when **initTutor()** is called will likely be important. Typically, **initTutor()** is called on the ready event, but it can be called at other times when delivered through different Learning Management Systems. If you dynamically generate components, then you might need to overload **initTutor()** to make sure everything is called in thecorrect order. To do this, simply define your own **initTutor(configuration)** in the global environment and make sure to call **CTATTutor.initTutor(configuration)** when you have finished generating all of your CTAT components. For example:
```javascript
<script>
function initTutor(configuration) {
  $.get('my_interface_information.xml').done(function(data) {
      // process 'data' which causes some new CTAT Components to be generated...
      CTATTutor.initTutor(configuration);
  });
}
</script>
```

<a href="https://github.com/CMUCTAT/CTAT/wiki/API">Next Topic \>\> </a>