# Tutor Authoring
* [Dynamic Interfaces](https://github.com/CMUCTAT/CTAT/wiki/Tutor-Authoring#dynamic-interfaces)
* [Formula Functions](https://github.com/CMUCTAT/CTAT/wiki/Tutor-Authoring#formula-functions)
* [Mass Production](https://github.com/CMUCTAT/CTAT/wiki/Tutor-Authoring#mass-production)
* [Creating a Quiz](https://github.com/CMUCTAT/CTAT/wiki/Tutor-Authoring#creating-a-quiz)

## Dynamic Interfaces

Steps in a behavior graph can be either student-performed (steps the student should perform) or tutor-performed (steps that the tutor itself should perform). While a student-performed step specifies behavior the student should perform while using the tutor, a tutor-performed step specifies an action that the tutor software will perform on the interface. Tutor-performed steps are therefore powerful links that can be used to complete problem-solving steps, make changes to the student interface such as hiding or showing a widget, or perform other actions that you specify.

![Image](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcRHViMGdFUXBrS0k)

By default, demonstrated steps are stored in the behavior graph as correct steps that a student should perform when using the tutor. Steps such as these have an actor of student; that is, they are performed by the student. For steps where the tutor performs the step, the actor is the tutor itself—a tutor-performed action.

### To specify a tutor-performed action

-   Create a new link (optional) - while in Demonstrate mode, demonstrate a step in the student interface. For steps that cannot be demonstrated (e.g., hiding an interface widget), create a blank step in the graph by right-clicking a node in the graph and choosing **Add Blank Step**.

-   Right-click (Windows) or Control+Click (Mac) on the action label of the link in the graph for which you'd like to specify a tutor-performed action.
-   Select **Edit Student Input Matching**
-   Set the **Selection**, **Action**, and **Input** fields. The selection is the value of the `id` attribute for the component, the action is the function (such as `SetVisible`), and the input is a value passed to the function.
-   To the right of Actor, select **Tutor (unevaluated)**

![Image](http://ctat.pact.cs.cmu.edu/docs/ctat_4_0/images/edit_tpa-tutor.png)

>**Note**: A tutor-performed action (TPA) can be evaluated or unevaluated. An evaluated TPA is executed by the tutor as if the student performed the step, while an unevaluated TPA means that the tutor will execute the step but will not evaluate the specified input or lock the widget. Use unevaluated TPAs for steps that cannot be demonstrated, such as hiding, locking and highlighting widgets, and for configuring the initial settings of a component (e.g., CTATNumberLine) at the beginning of a problem.

### Timing of tutor-performed actions

A tutor-performed action can be state-triggered or link-triggered. This option can be set at the bottom of the Edit Student Input Matching dialog. If "On current state" is selected, the tutor-performed action link is activated when the state preceding it becomes the current state. If "On previous link" is selected, the tutor-performed action link is activated when the link preceding it is traversed.

### Often used TPAs

Each component supports a number of specific function calls, but all components support a common set of calls. Below is the total list of common functions and their arguments:

-   **SetVisible** ()

   * **Argument**:  `<String>` true/false
   * **Description**: Show or hide the component named by the selection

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

### Defining your own TPAs

You can use the TPA methodology to call your own JavaScript functions directly from the graph. In order to do so, create a new empty link in the graph and open the **Edit Student Input Matching** dialog for that link. 
- For the Selection enter "root". 
- The Action can be any function name you define in JavaScript. Your function can take no more than one argument; the argument value is passed as a String.
- The Input field can hold any string you want to pass to your function, or you can leave it blank if your JavaScript function does not require an argument. 

Make sure that you set the **Actor** to **Tutor (unevaluated)** at the bottom of the dialog window. You can see the matcher configuration we've used for the corresponding JavaScript example below:

![Image](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcM1hubnp0aHFrQVk)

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
    tutoring_service_communication: "javascript"
 };	

 function ctatOnload ()
 {
   initTutor(myVars);
 }

 function myFunction(anInput)
 {
   // call this function from the graph with S ("root"), A ("myFunction"), I ("Some Value")
   alert(anInput);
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
## Formula Functions
Functions can be used in formulas to match student input and customize hint and error messages. See the documentation <a href="http://ctat.pact.cs.cmu.edu/index.php?id=formula-functions">here</a> for more information on using formulas.

## Mass Production

With HTML interfaces, in addition to specifying variables for student input in your template graph, you can also define variables in your interface. (If you are not already familiar with mass production in CTAT, an overview is available <a href="http://ctat.pact.cs.cmu.edu/index.php?id=massproduction">here</a>.) For example, if you used a CTATTextField component for a label in your interface and that label needs to be different for each problem, you can replace the text for the component with a mass-production variable.
```
<div id="textField1" class="CTATTextField" style="width:80px; height:25px;">My Label</div>
```
```
<div id="textField1" class="CTATTextField" style="width:80px; height:25px;">%(label1)%</div>
```
When you create a start state for your mass-production template graph with your interface connected to the authoring tools, the variables in the interface are stored in the graph. Merging your template graph and problems table to generate your final .brd files replaces the variables stored in the graph with values from the problems table. The variables in your interface are over-ridden by the values in the final .brd when you connect the interface and graph, so that the values in the graph display instead of the variables.

Refer to the documentation for individual HTML components for details on using mass-production variables.
 
## Creating a Quiz

CTAT can be used to create quizzes as well as tutors. In fact, almost any example-tracing tutor can be used as a quiz by simply changing the feedback policy set in a tutor's graph to one that suppresses feedback. 

If you are creating a new HTML interface and graph to use as a quiz, pre-test, or post-test, below are some guidelines.

HTML interface:
* A CTATDoneButton is _required_ in the interface.
* A CTATHintButton is not required; if included, it will be hidden from the student.
* A CTATHintWindow is optional. 

Behavior graph:
* Graphs for quizzes typically contain a single path with unordered steps.
* Select a feedback policy based on the behavior you prefer. The feedback policy can be set for a graph from the **Graph > Feedback Policy** menu in the authoring tools. 
* If using the **Hide All Feedback** policy, you might want to prompt the student to confirm that they are done. This prompt can be enabled from the **Graph > Confirm Done** menu.

### Feedback Policies
There are two policies that are commonly used for quizzes:
- **Hide All Feedback**: Behavior graphs that have this policy set display no feedback to the student. Hiding feedback includes the following: 
    * Bug messages and success messages are not displayed.
    * If the interface includes a CTATHintButton, the hint button is hidden so that the student cannot request hints. 
    * CTAT components do not highlight green or red based on the student's input. 
    * Students can answer questions in any order, and they can change their answers as many times as they like; only the final answer is submitted as the student's input when the Done button is clicked.
- **Hide feedback but require all steps**: In addition to the behavior for **Hide All Feedback**, this policy also requires that the student provide an answer to every question before submitting. If the student presses the Done button but has not answered every question, a message is displayed in the Hint window informing the student that they must enter a value for every question. (If the HTML interface does not include a Hint window, this message is displayed in a popup window.)

A third policy, **Hide feedback but enforce constraints**, is also available. No feedback will be displayed, but ordering and link traversal minimums and maximums are enforced.

<a href="https://github.com/CMUCTAT/CTAT/wiki/Logging-And-Deployment">Next Topic \>\> </a>