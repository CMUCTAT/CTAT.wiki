# Advanced Topics
* [Adding Internationalization Support](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#adding-internationalization-support)
* [Problem to Problem Navigation](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#problem-to-problem-navigation)
* [Using a Tutoring Service](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#using-a-tutoring-service)
* [Tutor Configuration](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#tutor-configuration)
* [Embedding a BRD File](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#embedding-a-brd-file)
* [Dynamically Creating CTAT Components](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#dynamically-generating-ctat-components)
* [CORS Headers](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#cors-headers)

## Adding Internationalization Support

We provide a means for authors and LMS developers to add support for alternative languages. Currently we provide a means for users to override the static text each tutor uses. In order to override these static strings all an author has to do is include a JavaScript file or JavaScript block as such:

```
var CTATLanguagePack =
{
        "HORIZONTAL" : "LR", // Accepted values are: LR, RL
        "VERTICAL" : "TB",      // Accepted values are TB, BT
        "LOADING" : "Please wait while the tutor is being loaded",
        "NEXTPROBLEM" : "Retrieving the Next Problem...",
        "CONGRATULATIONS_YOU_ARE_DONE": "Congratulations, you are done with this problem.",
        "DONE_WITH_PROBLEM_SET": "You are done with this problem set.",
        "SURE_YOU_ARE_DONE": "Are you sure you are done?",
        "TUTORDISCONNECTED" : "The tutor has disconnected. Please refresh the page.",
        "OUTOFORDER" : "You need to do other steps first, before doing the step you just worked on. You might request a hint for more help.",
        "DONE" : "Done",
        "HINT" : "Hint",
        "NEXT" : "Next",
        "REPLAY":"Replay",
        "PREVIOUS" : "Previous",
        "HIGHLIGHTEDSTEP" : "Instead of the step you are working on, please work on the highlighted step.",
        "NO_HINT_AVAILABLE" : "No hint is available at this step.",
        "DEFAULT_HINT_PREFIX_TEXT" : "Please enter \"",
        "DEFAULT_HINT_SUFFIX_TEXT" : "\" in the highlighted field.",
        "DEFAULT_HINT_PREFIX_SELECT" : "Please select \"",
        "DEFAULT_HINT_SUFFIX_SELECT" : "\" from the highlighted menu.",
        "DEFAULT_HINT_BUTTON" : "Please click the highlighted button.",
        "DEFAULT_HINT_PREFIX" : "Please answer \"",
        "DEFAULT_HINT_SUFFIX" : "\" on the highlighted element.",
        "NOTDONE" : "I'm sorry, but you are not done yet. Please continue working.",
        "UNABLE_TO_LOAD" : "Unable to load: ",
        "FILE_IS_MISSING" : " - Either the file is missing, you are trying to use the file:// protocol, there is a network barrier, or the URL is in a different domain and permission to retrieve data from that server is denied.",
        "AUTHORPLEASECLOSE" : "Authoring Tools disconnected. Please close this page.",
        "ERROR_502" : "Error contacting the server, please refresh the page and try again (HTTP status 502: gateway response).",
        "ERROR_CONN_TS" : "Connection refused by tutoring service, please check your server or contact an administrator.",
        "ERROR_CONN_LS" : "Connection refused by the logging server, please check your connection or contact an administrator.",
        "AWAITING_OTHER_COLLABORATORS": "Waiting for other team members...",
        "YOUR_COLLABORATOR": "Your team member ",
        "COLLABORATOR_QUIT_CLICK_OK": "has quit. Please click OK to exit, then restart the problem.",
        "COLLABORATOR_QUIT_CLICK_X": "has quit. Please click the red X at top right to exit, then restart the problem.",
        "TYPING": "Typing...",
        "YOUR_STUDENT": "Your student ",
        "EXIT_BECAUSE_COACHED_STUDENT_JOINED_OK": "has resumed work. Please click OK to exit, then restart the problem to join that session.",
        "EXIT_BECAUSE_COACHED_STUDENT_JOINED_X": "has resumed work. Please click the red X at top right to exit, then restart the problem to join that session.",
        "LINK_NOT_TRAVERSABLE": "The cannot be traversed because its type prevents traversal or its maximum traversal count is 0",
};

```
For example, here is a German translation for these messages:
```
var CTATLanguagePack = {
    "HORIZONTAL": "horizontal",
    "VERTICAL": "vertikal",
    "LOADING": "Einen Moment bitte, der Tutor wird geladen",
    "NEXTPROBLEM": "Das nächste Problem wird geladen...",
    "CONGRATULATIONS_YOU_ARE_DONE": "Herzlichen Glückwunsch, Sie sind fertig.",
    "DONE_WITH_PROBLEM_SET": "Sie sind noch nicht fertig.",
    "SURE_YOU_ARE_DONE": "Sind Sie sicher, dass Sie fertig sind?",
    "TUTORDISCONNECTED": "Der Tutor hat die Verbindung verloren, bitte laden Sie die Seite neu.",
    "OUTOFORDER": "Sie müssen erst andere Schritte bearbeiten, ehe Sie diesen angehen können. Sie können einen Tipp für mehr Hilfe anfordern.",
    "DONE": "Erledigt",
    "HINT": "Tipp",
    "NEXT": "Nächster",
    "REPLAY": "Abspielen",
    "PREVIOUS": "Vorangehender",
    "HIGHLIGHTEDSTEP": "Bitte bearbeiten Sie zuerst den markierten Schritt.",
    "NO_HINT_AVAILABLE": "Es hat keinen Tipp zu diesem Schritt.",
    "DEFAULT_HINT_PREFIX_TEXT": "Bitte geben Sie  ",
    "DEFAULT_HINT_SUFFIX_TEXT": " in das markierte Feld ein.",
    "DEFAULT_HINT_PREFIX_SELECT": "Bitte wählen Sie ",
    "DEFAULT_HINT_SUFFIX_SELECT": " vom markierten Feld aus.",
    "DEFAULT_HINT_BUTTON": "Bitte klicken Sie den markierten Knopf.",
    "DEFAULT_HINT_PREFIX": "Bitte antworten Sie ",
    "DEFAULT_HINT_SUFFIX": " im markierten Element.",
    "NOTDONE": "Entschuldigung, aber Sie sind noch nicht fertig.",
    "UNABLE_TO_LOAD": "Kann nicht laden: ",
    "FILE_IS_MISSING": " - Entweder ist eine Date nicht vorhanden, oder Sie verwenden das the file:// Protokoll, es gibt eine Netzwerkstörung, oder die URL ist auf einer andere Domain und Sie haben nicht die Berechtigung auf diese zuzugreifen.",
    "AUTHORPLEASECLOSE": "CTAT hat die Verbindung verloren. Bitte schlisesen Sie diese Seite.",
    "ERROR_502": "Die Verbdinung zum Server konnte nicht hergestellt werden, bitte laden Sie die Seite neu (HTTP status 502: gateway response).",
    "ERROR_CONN_TS": "Die Verbindung zum Tutorserver war nicht möglich, bitte überprüfen Sie Ihre Verbindung oder kontakieren Sie eine Administrator:in.",
    "ERROR_CONN_LS": "Die Verbindung zum Logserver war nicht möglich, bitte überprüfen Sie Ihre Verbindung oder kontakieren Sie eine Administrator:in",
    "AWAITING_OTHER_COLLABORATORS": "Warte auf andere Teammitglieder...",
    "YOUR_COLLABORATOR": "Ihr Teammitglied ",
    "COLLABORATOR_QUIT_CLICK_OK": "hat die Seite verlassen. Bitte klicken Sie auf OK um die Seite zu verlassen, und starten Sie das Problem anschliessend neu.",
    "COLLABORATOR_QUIT_CLICK_X": "hat die Seite verlassen. Bitte klicken Sie das rote X oben rechts an um den Tutor zu verlassen und öffnen Sie das Problem danach neu.",
    "TYPING": "Tippt...",
    "YOUR_STUDENT": "Ihr:e Student:in/Schüler:in",
    "EXIT_BECAUSE_COACHED_STUDENT_JOINED_OK": "hat die Arbeit wiederaufgenommen. Bitte klicken sie auf OK, um die Seite zu verlassen. Anschliessend können Sie das Problem neu Starten um an dieser Sitzung teilzunehmen.",
    "EXIT_BECAUSE_COACHED_STUDENT_JOINED_X": "hat die Arbeit wiederaufgenommen. Bitte klicken sie auf das rote X, um die Seite zu verlassen. Anschliessend können Sie das Problem neu Starten um an dieser Sitzung teilzunehmen.",
    "LINK_NOT_TRAVERSABLE": "Der Schritt kann nicht durchlaufen werden, weil sein Typ dies verbietet, oder weil die maximale Anzahl Durchläufe überschritten wurde.",
};
```
Please make sure this is added before the link tag that loads the ctat.min.js library. For example, this would be a proper way to include such a language pack file:
```
<script src="https://cdn.ctat.cs.cmu.edu/releases/latest/jquery.min.js"></script>
<script src="http://yourwebsite.com/german.language.js"></script>
<script src="https://cdn.ctat.cs.cmu.edu/releases/latest/ctat.min.js"></script>
```
If you developed your tutor in a package in the web-based CTAT authoring tool, you may have included your translation file in your package. For instance, the Assets/ subfolder of the package's HTML/ folder is a conventional place for custom JavaScript. In that case, your script reference is relative to the HTML file:
```
<script src="Assets/german.language.js"></script>
```

## Problem to Problem Navigation

Our API allows you to assign what we call a 'done processor'. It's a function that gets called when the problem is finished. We consider a problem finished when the student has clicked and traversed the done step successfully. Of course this can be quite subtle since the graph or the cognitive model might operate in suppressed feedback mode. In those cases please consult our documentation on graph behavior. For most cases however the meaning of 'done' and complete is pretty straightforward.

Assign a done processing function like this:
```
function myDoneFunction (aSummary, nextProblem) { 
   // Inspect the problem summary aSummary xml in case
   // you need to get more information about how well the student
   // did
   
   nextProblem();  // Use the provided callback to advance to the next problem or specify your own, e.g.
                   //  document.location.href = "myNextPage.html";  
}

CTATCommShell.commShell.assignDoneProcessor ("myDoneFunction");
```
Normally the tutor will be configured by the ctatloader.js file to work directly with the API of the LMS it runs in. In those cases you do not have to worry about how to go to the next problem or how to finish a sequence of problems. Use the code above only for those cases where you want to have full control as to what the tutor does when the student finished.

Your function will be called with a String argument called aSummary, which contains a block of XML the LMS or any other system needs to know the full state of the student within the context of the problem he or she just finished. It might also contain information of previously finished problems.

**Example Problem Summary**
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

## Using a Tutoring Service

You can split a tutor's functionality into 1) the user interface the student interacts with, and 2) the software that generates the customized instruction and feedback. We call that second piece of functionality the _tutoring engine_. The tutoring engine is available in JavaScript (for example-tracing tutors only) and in Java (for example-tracing and cognitive tutors).

![CTAT Tutor Overview](http://ctat.pact.cs.cmu.edu/images/wiki/ctat-tutoring-engine.png)

By default, deployed HTML interfaces use the JavaScript tutoring engine. For some projects, however, you might choose to use the Java version, especially if you want to use a cognitive model written in Jess. HTML tutors can use the Java tutoring engine by connecting to the Java **Tutoring Service**. If you deploy your tutor to TutorShop, the TutorShop server runs a tutoring service that tutors can connect to.

If you want to run your own tutoring service, you will need:

-   A web accessible place to store your .html and BRD files.
-   The Tutoring Service executable installed with CTAT.

The Tutoring Service listens for incoming connection requests on HTTP port 12022 by default.

> **Note**
>
> The Tutoring Service also listens on port 12043 for HTTPS, port 20080 for websocket, port 20443 for secure websocket, and port 1502 for TCP connection requests.

For HTML tutors you will want to configure them to use HTTP as shown in the example below. 
- Set the communication type as "http". 
- Set the host name of the machine running the Tutoring Service. You can use "http://localhost" only if your tutors and Tutoring Service are on the same machine.
- Set the default HTTP port (12022) in your tutor configuration.

```html
<html>
<head>
<link rel="stylesheet" href="https://cdn.ctat.cs.cmu.edu/releases/latest/CTAT.css"/>

<style>
html,body { width: 100%; height: 100%; margin: 0px; padding: 0px; }
</style>

<script src="https://cdn.ctat.cs.cmu.edu/releases/latest/jquery.min.js"></script>
<script src="https://cdn.ctat.cs.cmu.edu/releases/latest/ctat.min.js"></script>
<script src="https://cdn.ctat.cs.cmu.edu/releases/latest/ctatloader.js"></script>

<script>

 var myVars = 
 {
   question_file: "ctat-manual-tutor-creation-example-01.brd",
   tutoring_service_communication: "http",
   remoteSocketURL: 'http://localhost',
   remoteSocketPort: '12022'
 };	

 function ctatOnload ()
 {
   initTutor(myVars);
 }

</script>
</head>
<body>
   ...
</body>
</html>
```

**To start the Tutoring Service:**
- On Windows, double-click the TutoringService.exe file in the CTAT installation directory.
- On Macs, double-click the TutoringService.command file in the CTAT installation directory.

If you need to use a port other than the default, you can create a batch file that starts the Tutoring Service with the appropriate command line arguments. For example, the following command starts a Tutoring Service (on Windows) with HTTP port 8081:
```
java -cp ".;..;lib\ctat.jar" -DDebugCodes=tsltsp,tsltstp  edu.cmu.pact.TutoringService.LauncherServer -t 1499 -h 8081
```

The Tutoring Service can work with both Flash and HTML tutors, which is why you see two port specifications in the command-line arguments. For HTML tutors you want to configure the **-h** port and set that in your tutor configuration.
```html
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
```

## <a name="configuration"></a>Tutor Configuration

In some of the tutor examples and HTML fragments, you've seen how you can set parameters that determine how a tutor starts up and how it should behave. The relevant part in your .html file would look something like this:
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

You can configure a tutor to run in _standalone mode_ (in a web server like Apache, for example) by providing values for predefined configuration parameters. In the example above we use two of them to tell the tutor where the brd file is located and how the tutor should communicate with the example tracer code. There are many available configuration parameters you can use to test and run your tutor in your own web server. Please be advised though that, when you run via an LMS (such as TutorShop, Moodle, EdX, Blackboard, etc.), the LMS will overwrite the parameters as it sees fit. *Note that, in the following table, only those parameters marked with :small_orange_diamond: will not be overwritten by the LMS. All other parameters will be overwritten.*

The following configurable parameters are available:

### Tutoring Parameters

**Parameter Name** | **Default Value** |  **Description**   
------------------------ | -------------------- | --------------------- 
BehaviorRecorderMode|"AuthorTimeTutoring"|The mode of the tutor when connected to Java. Possible values are: "AuthorTime" (for connecting to the Authoring Tools) and "AuthorTimeTutoring" (for connecting to a Java Tutoring Service).
remoteSocketPort|"20080"|The port on which the Java Tutoring Service is listening.
remoteSocketURL|"<http://localhost>"|The host name of the machine running the Java Tutoring Service. 
tutoring\_service\_communication|'javascript'|'socket' (Flash-Java), 'javascript' (HTML or Flash), 'http' (HTML-Java), 'https' (HTML-Java), 'applet', 'websocket' (HTML-CTAT)
question\_file| |The path to the behavior graph to load. Can be a relative path (if the BRD is located on the same machine as the interface), in which case the path is relative to the HTML file, or a full URL.
ssl|"off"|_Not used._
sui|""|_Not used._
centerTutor|false|_Not used._
previewMode|false|_Not used._
keyboard|"disabled"|_Not used._

### Logging Parameters

**Parameter Name** | **Default Value** |  **Description**   
------------------------ | -------------------- | --------------------- 
auth\_token | "none" | A unique authorization token.
dataset\_level\_name[1-9]| |**Required for logging.** Can specify multiple nested levels. _Example:_ "dataset_level_name1=Fractions" "dataset_level_type1=unit"
dataset\_level\_type[1-9]| |**Required for logging.** Can specify multiple nested levels. _Example:_ "dataset_level_name2=FractionAddition" "dataset_level_type2=Section"
dataset\_name|"none"|**Required for logging.** Appears in DataShop as the name of the dataset, e.g., "MyDataset".
class\_name|"DefaultClass"|Name of the class.
instructor\_name|"none"|Name of the instructor.
Logging|"None"|**Required for logging.** Supported value is "ClientToLogServer"
log\_service\_url|"<http://pslc-qa.andrew.cmu.edu/log/server>"|**Required for ClientToLogServer logging.** The URL of a web service for logging. The default value is the URL of the Pittsburgh Science of Learning Center (PSLC) DataShop QA logging server, which should be used for testing only. When logging for a PSLC study, log to the DataShop production machine: http://learnlab.web.cmu.edu/log/server
log\_to\_disk\_directory|'.'|**Not supported for HTML tutors.** The path name for the directory in which disk logging files will be stored. If the value is a relative path, it is relative to the Java Tutoring Service executable.
problem\_name|"none"|**Required for logging.** The name of the problem.
SessionLog|"true"|'true' or 'false'. Determines whether or not to send a session log message at the beginning of a session. If true, the tutor should send the session log, not the LMS.
school\_name|"none"|School where these data will be collected.
session\_id|"none"|Generated by the learner management system (LMS) and used in all log messages.
skills|""|XML containing the set of skills of interest for the current tutor.
source\_id|"PACT\_CTAT\_HTML5"|"PACT\_CTAT\_HTML5" or "FLASH\_PSEUDO\_TUTOR" or "CTAT\_JAVA\_TUTOR"
study\_condition\_name|""|Name to identify the research study condition; can specify multiple conditions that apply to these data (e.g., study_condition_name1=mycondition).
study\_condition\_type|""|Type of study condition; can specify multiple conditions that apply to these data.
study\_condition\_description|""|A description of the study condition; can specify multiple conditions that apply to these data.
study\_name|"Study1"|Research study name.
user\_guid|"none"|User id.
DeliverUsingOLI|false|If the tutor is deployed within the OLI course delivery system, set this to true. If DeliverUsingOLI is false, you (or the LMS) are responsible for authentication and providing values for the following parameters: user\_guid, session\_id, auth\_token, container\_id, source\_id and external\_object\_id. 

### LMS/Sequencing Parameters

**Parameter Name** | **Default Value** |  **Description**   
------------------------ | -------------------- | --------------------- 
admit\_code | "ies" | 
authenticity\_token | "none" | 
curriculum\_service\_url| |URL used to send the problem summary to an LMS (such as TutorShop) for processing.
expire\_logout\_url|"none"|'[host]/admin/logout?type=expire'. Command that logs the user out on session expiration.
info|""|An HTML string containing the problem caption (for TutorShop).
instrumentation\_log|"off"|Debugging parameter. 'off', 'on' or 'verbose'
problem\_position|"none"|
problem\_started\_url|"none"|
problem\_state\_status|"empty"|'empty', 'complete', or 'incomplete'
refresh\_session\_url|"none"|'[host]/admin/refresh_session'
restore\_problem\_url|"none"|'[host]/restore_student_assignment/[parameters]'
run\_problem\_url|"none"|'[host]/run_student_assignment/[parameters]' or '[host]/run_problem_set/[parameters]'. Command that starts the next tutor. Location from which to receive the next problem (as HTML).
session\_timeout|"none"|Number of seconds to wait before the session times out.
student\_problem\_id|"none"|
student\_interface|"none"|current tutor's full path. Used for loading assets given a relative path, and for reuse_swf.
target\_frame|"none"|Name of the HTML frame where tutor is run.
TutorShopDeliveryMethod|"sendandload"|

## Embedding a BRD File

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
## Dynamically Generating CTAT Components

The current assumption is that all of the CTAT components needed for your interface are already in the DOM when **initTutor()** is called. If you would like to generate components dynamically, for example, based on some other external specifications, then controlling when **initTutor()** is called will likely be important. Typically, **initTutor()** is called on the ready event, but it can be called at other times when delivered through different Learning Management Systems. If you dynamically generate components, then you might need to overload **initTutor()** to make sure everything is called in the correct order. To do this, simply define your own **initTutor(configuration)** in the global environment and make sure to call **CTATTutor.initTutor(configuration)** when you have finished generating all of your CTAT components. For example:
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

## CORS Headers

At some point you might want to enable CORS headers in your Apache installation. This ensures that your tutors can load assets from your webserver no matter where you deployment. For more information on how to enable this feature, please see the official [CORS](http://www.w3.org/wiki/CORS_Enabled#For_Apache) documentation for Apache and other servers.

[From Wikipedia](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing):

Cross-origin resource sharing (CORS) is a mechanism that allows restricted resources (e.g. fonts) on a web page to be requested from another domain outside the domain from which the resource originated.

A web page may freely embed images, stylesheets, scripts, iframes, videos and some plugin content (such as Adobe Flash) from any other domain. However embedded web fonts and AJAX (XMLHttpRequest) requests have traditionally been limited to accessing the same domain as the parent web page (as per the same-origin security policy). "Cross-domain" AJAX requests are forbidden by default because of their ability to perform advanced requests (POST, PUT, DELETE and other types of HTTP requests, along with specifying custom HTTP headers) that introduce many cross-site scripting security issues.

CORS defines a way in which a browser and server can interact to safely determine whether or not to allow the cross-origin request. It allows for more freedom and functionality than purely same-origin requests, but is more secure than  simply allowing all cross-origin requests. It is a recommended standard of the W3C.




