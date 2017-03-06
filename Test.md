CTAT Basics
===========

Interface Overview
------------------

The Cognitive Tutor Authoring Tools (CTAT) interface is composed of modular windows that are grouped and arranged to form 'views'. A view is a collection of windows arranged in a specific layout. Depending on your task, you may only want to see a subset of all available windows in your 'view'.

By default, CTAT has grouped and arranged the windows that are likely to be useful for the given tutor type you're working on. This means that when you switch tutor types, your view will automatically switch for you.

Switching Views
---------------

To switch views, select a new tutor type from the [Tutor Types](#tutor_types) combo box. Your view should update to reflect the change.

To modify your current view, add or remove windows, resize the current windows, and/or position the windows differently in or out of the dock. The dock is the layout mechanism that maintains all of the windows (tools) within the larger CTAT window.

After customizing your view, the new view will be saved in your preferences file for that tutor type so that opening CTAT again shows the same customized view.

You can customize the view for each of CTAT's tutor types.

### Window Docking

Each tool in CTAT can be 'docked' to the main window. Below are descriptions of operations you can perform on any tool window. You can shift the dock 'grid' at any time by clicking and dragging the lines that divide the tool windows.

Select the new window (one that is unchecked) from the menu Windows &gt; Show Window.

Click the dock icon ![](images/dock-dock.png) in either the upper-right or upper-left corner of the tool window; or right-click (Windows) the tool name in the upper-left corner of the window and select 'dock'.

Click the undock icon ![](images/dock-undock.png) in either the upper-right or upper-left corner of the tool window; or right-click (Windows) the tool name in the upper-left corner of the window and select 'undock'.

Click the window's title bar and drag the window across the dock to the desired location. A gray outline will preview the potential location of the dragged window. Release the mouse button when you would like to place the window at the outlined location.

Select the existing window (one that is checked) from the menu Windows &gt; Show Window; alternatively, you can right-click (Windows) or CTRL+Click (Mac) the window title bar and select Close.

Tutor Types
-----------

CTAT enables you to create two main types of tutors: Example-tracing Tutors, which can be created without programming, but require problem-specific authoring; and Cognitive Tutors, which require programming a cognitive model of student problem solving, but support tutoring across a range of similar problems.

There are a few factors that may influence your decision regarding which tutor type to build:

-   the complexity of the tutor problems (i.e., the problems that students solve as they work with the tutor);

-   whether many problems of the same type need to be developed;

-   how many alternative solutions paths exist for each problem;

-   whether subtle ordering constraints exist on the steps within the tutor problems;

-   whether later steps in a problem depend on earlier steps; and

-   whether in-house expertise in AI programming is available to develop a cognitive model.

If you are new to the process of creating a tutor, we recommend that you start with an Example-tracing Tutor.

For more information on the different types of tutors, see the [Tutor Types page](http://ctat.pact.cs.cmu.edu/index.php?id=tutortypes) on the CTAT web site.

### Example-tracing Tutor

An Example-tracing Tutor is based on a single problem representation stored in a behavior graph (a BRD file, or behavior recorder data, file). You create a behavior graph by first defining the problem's initial state in the student interface and storing the initial state in the "start state" (that is, by creating the first node in the behavior graph. Then, using CTAT's built-in Behavior Recorder, you demonstrate problem-solving steps in the student interface, creating links and states that correspond to each step. (See [Example-tracing Tutors](#using_CTAT-example-tracing) for more on creating an Example-tracing Tutor.)

An Example-tracing Tutor works by comparing student actions to steps recorded in a graph. If the student action is represented in the graph as a correct action, the tutor marks the student action as correct; if the student action is represented in the graph as an incorrect action, or if the student action is not in the graph, the tutor marks the student action as incorrect. In addition to storing whether or not a student action is correct, the behavior graph stores a representation of step order, hint messages, error feedback messages, and other parameters. For more information on behavior graph (BRD) files, see [section\_title](#working_with_brds).

By default, the following tools are shown when the Example-tracing Tutor type is selected:

-   Graph

-   Group Editor

A Graph window is the only tool window required to create an Example-tracing Tutor. In addition, you will need a student interface built in HTML, Java or Flash in which to demonstrate behavior. (The Group Editor allows you to specify whether steps can be completed in any order or sequential order.)

To start creating an Example-tracing tutor, see [Example-tracing Tutors](#using_CTAT-example-tracing), or try the CTAT tutorial on [building an example-tracing tutor for the domain of fraction addition](http://ctat.pact.cs.cmu.edu/tutorials/3.1/example-tracing_tutor_for_fraction_addition).

### Cognitive Tutor (Jess)

A Cognitive Tutor is based on a rule-based cognitive model of student problem-solving knowledge (modeled in Jess). This cognitive model is commonly applicable to various problems in the same domain. You create a cognitive model by writing production rules that characterize the variety of strategies and misconceptions students may acquire. (Cognitive Tutors are sometimes are also called "Production Rule Tutors", a reference to the production rules you create.)

During problem solving, the Cognitive Tutor follows the student in a process called model tracing. In model tracing, the tutoring system maintains a model of problem solving that is 'traced' (compared) against the student's actions. Feedback during problem-solving is given based on current state of the model (also called working memory) and the rules that represent student cognition and action.

By default, the following tools are shown when the Cognitive Tutor (Jess) type is selected:

-   Graph

-   Conflict Tree

-   WME Editor

-   Jess Console

These tools are explained in detail in the section [Cognitive Tutor (Jess) Tools](#cog_tutor_jess_tools).

### Cognitive Tutor (TDK)

> **Caution**
>
> The Cognitive Tutor (TDK) tutor type is not supported in this version of CTAT.

A Cognitive Tutor (TDK) is a tutor based on the TDK (Tutor Development Kit) production rule language. This tutor type requires access to a LISP rule engine, which is not included with CTAT.

The TDK modeling language was used to develop the Algebra and Geometry Cognitive Tutors.

### Simulated Student

> **Caution**
>
> The Simulated Student tutor type is not supported in this version of CTAT.

Simulated Student, or Sim St, is a CTAT module that learns cognitive skills from model solutions demonstrated by human problem-solvers.

Using Sim St, an author demonstrates solutions to problems in a domain using a student interface connected to CTAT. The Simulated Student observes those demonstrations and generates a set of Jess production rules that replicate the problem-solving steps demonstrated. These production rules are generalizations of the observed behavior. If these generalizations are correctâ€”i.e., are correct implementations of the actual task that is being taughtâ€”then they can be added to the cognitive model as correct rules. If the generalizations are incorrect but "plausible" (in the sense that a student might adopt the incorrect conception), then they can be added to the cognitive model as buggy rules. Both correct and buggy rules would form the cognitive model of a Cognitive Tutor, allowing the tutor to perform its usual functions, namely, model tracing and scaffolding.

Access to Simulated Student functions can be found on the CTAT menu Sim. Student.

More information on Simulated Student can be found at the project home page, <http://www.simstudent.org/>.

Authoring Modes
---------------

CTAT has three authoring modes for creating tutors. Since tutor development is inherently an iterative process, you will probably switch modes often while creating a tutor.

### Set Start State

In Set Start State mode, you define the initial state for the tutor problem by interacting with the student interface. Each problem has an initial start state, which is shown as the first state in the behavior graph. For example, the given fractions (1/4 and 1/6) are defined as the initial state in the sample Fraction Addition tutor. The Set Start State mode is the default mode for all new behavior graphs.

You must define a start state for your graph before you can demonstrate steps for the problem. With your student interface connected to an empty graph window, you enter or select values in the student interface, then create the "start state" node in the graph.

You can modify the initial state of the problem at any time during authoring. To enter Set Start State mode, select Set Start State from the combo box at the top of the CTAT window. The tutor state will switch to its initial state, allowing you to enter or modify values in the student interface that will be shown to the student.

> **Caution**
>
> Changing the start state for an existing graph does not ensure that new values you enter for the start state will be consistent with values throughout the rest of the graph. For example, if you change the given values in the fraction addition tutor, the other steps in the graph will still refer to the solution of the old problem (fraction addition with the old given values). If this is the case for your tutor, edit the rest of the tutor so that the values are consistent, or re-create the behavior graph (useful if it's a short problem with few steps).

### Demonstrate

In Demonstrate mode, you demonstrate student problem-solving by interacting with the student interface. Interactions you perform in the student interface will be recorded in the behavior graph connected to the student interface. For each interaction, the Behavior Recorder creates a new link between the current node and new child node.

Any sequence of demonstrated actions will be recorded in the graph as a single branch. To create new branches (for example, from a point in the middle of an existing branch), click a state in the graphâ€”the student interface will update to reflect that stateâ€”and demonstrate a new path.

### Test Tutor

Test Tutor mode previews how your tutor will behave when interacting with students. In this mode, you can play a student attempting to solve a problem. You can also test the tutor, or make changes to the graph and/or production rules.

CTAT Preferences
----------------

CTAT Preferences define the default settings for the Authoring Tools. Use the Tools &gt; CTAT Preferences dialog to define how you want the tools to operate.

### Global Preferences

These preferences control the behavior of the Authoring Tools environment. All preference settings are global and take effect immediately.

#### Workspace

This setting defines the folder in which you store your tutors.

Select a workspace  
The default top-level folder for files created while authoring. Relative paths are relative to the folder from which the current student interface was loaded. If the value is empty or no interface is loaded, the location is relative to the current working directory.

#### General

These options define the general behavior of the Authoring Tools.

Show Tutor Type Save Dialog  
If enabled, attempting to save a graph with a new Tutor Type will prompt the display of a confirmation dialog.

Log Replay Tutors Folder  
The default top-level folder for tutor files (student interfaces and behavior graphs) stored locally to support the Replay from Log and Replay from DataShop Export features. If the value is a relative pathname, its relative to the current directory where the authoring tools (or Tutoring Service) was started. The value "." (dot, by itself) indicates this directory.

#### Graph Window

These options define the default settings for editing graphs in the Graph window.

Use Group Dragging  
If enabled, dragging one node in the graph will drag all child nodes; otherwise, only the one node will move.

Allow Changing Preferred Path  
If enabled, links in the graph can be designated as preferred, customizing the preferred problem-solving path. Enabled by default.

Enable Link Traversal Counts  
If enabled, the Behavior Recorder will count link traversals in demonstrate mode, and display them in the graph.

Always Link Similar States  
While demonstrating an alternate path, you may demonstrate a step that matches If enabled, the Behavior Recorder will never prompt you about whether or not to link states when it detects that the current state of the student interface matches an existing state in the behavior graph; instead, the Behavior Recorder will always link the similar states. If this preference is disabled, the Behavior Recorder will always ask whether to link to a similar existing state, or to create a new state.

#### New Graphs

These options define the default settings to be used for all new behavior graphs you create. For example, if you prefer that all new graphs allow the student to perform steps in any order by default, you would enable the Unordered Mode option.

> **Note**
>
> Individual graphs can have settings that override the preferences if desired. To change any of these settings for a single graph, see [section\_title](#behavior_graph_options)

Case Sensitive Exact Matching  
If enabled, student input during tutoring must match the case of the input recorded in the graph for the input to be considered correct. This setting applies to Exact Matches only; other types of input matching (e.g., wildcard, regular expression) are not affected.

Unordered Mode  
If enabled, the top-level group of the behavior graph is 'unordered'. In a graph with no other ordering constraints (ie, groups), this means that a student can perform the actions recorded in the graph in any order; otherwise the actions must be performed in the order shown in the graph, from start state to done state. See [section\_title](#link_groups_and_ordering_constraints) for more information.

Feedback Policy  
Determines if and when tutor feedback (hints and correct/incorrect indications) is displayed to the student.

-   Show All Feedback: the tutor displays feedback immediately as the student works through each step.

-   Delay Feedback: the tutor will display feedback only when the student presses the Done button, and then only if the problem is incomplete because some steps are incorrect or left undone. No hints will be displayed, but correct/incorrect indications will be shown for all steps done so far.

-   Hide All Feedback: the tutor never displays feedback.

-   Hide feedback but require all steps: no feedback will be displayed, but if the student has not completed all steps, pressing the Done button displays a message instructing the student to complete the steps. This can be useful, for instance, in quizzes or tests.

-   Hide feedback but enforce constraints: no feedback will be displayed, but ordering and traversal minimums and maximums are enforced.

Hint Policy  
Determines how hints are chosen in example-tracing tutors.

-   Always Follow Best Path: the tutor's choice for a hint will depend on the behavior graph and ignore any prior error or current selection.

-   Bias Hints by Current Selection Only: the tutor's first choice for a hint will depend only on the user interface component presently selected. If no component is selected, default to show the hint on the best next step in the behavior graph.

-   Bias Hints by Prior Error Only: the tutor's first choice for a hint will depend only a student's immediately-preceding error. If no component is selected, default to show the hint on the best next step in the behavior graph.

-   Use Both Kinds of Bias: the tutor will first try to choose a hint that addresses a student's immediately-preceding error, then try for a hint on the user interface component presently selected, and finally default to show the hint on the best next step in the behavior graph.

Lock Widgets on Correct Action  
If enabled, a student's correct input to a component will lock that component. Otherwise, the student is able to change a component's value after a correct answer. Enabled by default.

Highlight Right Selection  
If enabled, a message such as â€œPlease work on the highlighted stepâ€� will be shown to the student when the student interacts with a widget not specified on the next correct action link in the graph and the widget that the student should be working on is highlighted. This message can be changed for an individual graph by selecting the Edit Out of Order Message option from the Graph menu. Note: Disabling this feature may be useful in cases where highlighting the correct widget gives away the answer (e.g., when the correct widget is a button). For unordered steps, the next correct action link is the next link within the current unordered group that is both preferred and untraversed.

#### Java Tutors

These options define the default settings for Java student interfaces. These settings apply to all Java tutors run in the Authoring Tools environment.

Use Login Window  
If enabled, a CTAT log-in window will be presented to the student before they can use the tutor. The log-in window prompts for a username and password for the purposes of logging, though only username is required. Neither username or password is authenticated. Using the log-in window in combination with the `Log to Disk` preference ensures that the student-entered username will be used in the file name of the log file.

Confirm Student Quit Question  
Defines the text displayed on a confirmation dialog when the student tries to quit a Java tutor. If empty, then no confirmation dialog is shown.

#### Logging

These options define how logging of student-tutor interactions should work. These settings apply to Java, HTML and Flash tutors run in the Authoring Tools environment, and HTML and Flash tutors run in the CTAT Tutoring Service environment. Note: For HTML and Flash tutors, these options can be set/over-ridden by parameters passed to the tutor at run-time.

Log to Disk (Java tutors only)  
If enabled, log messages are generated by the Java server and recorded in disk files. The location for storing these files is determined by the `Disk
                Logging Directory` preference. If the `Use
                Login Window` preference is enabled, disk logs will be named using the student's username as the first part of the file name; otherwise, the system log-in name will be used in the file name.

Enable Logging Service (HTML and Flash tutors)  
If enabled, log messages received by the Tutoring Service from the tutor are saved to disk. The location for storing these files is determined by the `Disk
                Logging Directory` preference.

Disk Logging Directory  
The path name for the directory in which disk logging files will be stored. This can be an absolute or relative path (relative to the current directory where the authoring tools or the Tutoring Service was started).

Log to Remote Server (Java tutors only)  
If enabled, log messages are generated by the Java server and sent to a logging server URL.

Forward Logging Service Data (HTML and Flash tutors)  
If enabled, log messages received by the Tutoring Service are also forwarded to a logging server URL.

Logging Server URL  
URL of the logging server. For PSLC experiments, this is typically a LearnLab server.

Enable Author Logging (Java, HTML or Flash)  
If set, then author actions are logged when logging is turned on.

#### Jess Tools

These options affect the Jess tools.

Cognitive Model Folder  
The default location for CTAT to check for cognitive model files. Unless explicitly set, this folder is set to the folder from which the current Java student interface was loaded, or the folder from which the last behavior graph was loaded.

Chain  
Turns on chaining in the Jess Console.

Firable  
Turns on Firable options in the Jess Console.

Break on Exceptions  
Break when an exception occurs in the Jess Console.

Maximum Depth of Tree  
The maximum number of times a rule can be chained to another in the Conflict Tree. Default number is 5.

Maximum Number of Bug Rules  
The maximum number of bug rules displayed in the Conflict Tree. Default number is 4.

Use Salience  
If enabled, the production system will interpret salience defined in production rules. See the [Jess Wiki](http://www.jessrules.com/jesswiki/view) page on [salience usage tips](http://herzberg.ca.sandia.gov/jesswiki/view?SalienceUsageTips) for more information.

#### External Tools

Default preferences for external systems.

Use Dialog System  
Enables communication with a natural language system.

Invoke Browser on External URL  
Invokes the computer's default browser whenever the student traverses a link marked with a URL in the Attach Dialogue dialog. The URL is formed by combining the External URL for Link Traversal (defined below) and link-specific data.

External URL for Link Traversal  
The base URL used for links that specify invoking a web browser. This URL is only valid if the Invoke Browser on External URL option is turned on.

Using the Tools
===============

This chapter describes using the various tools in CTAT that allow you to create and test tutors.

Getting Started
---------------

To create a new tutor, or to work with an existing tutor, start by opening the version of CTAT that corresponds to the tutor technology you've used or want to use for the student interface. (You can try using one of the example student interfaces installed with CTAT as a starting point to familiarize yourself with the tools.)

1.  Open the version of CTAT corresponding to the user interface technology you would like to use:

    -   To work with an HTML tutor or a Flash tutor, open CTAT for HTML and Flash.

    -   To work with a Java tutor, open CTAT for Java.

2.  Open the student interface:

    -   To open an HTML student interface, select File &gt; Launch HTML Interface, and select the .html file representing the student interface.

    -   To open a Java student interface, select File &gt; Open Student Interface, and select the Java class file representing the student interface.

    -   To open a Flash student interface, either open the Flash source file (.FLA) in the Flash IDE and test the Flash movie or open the Flash movie (.SWF) in the Flash Player directly.

3.  With the student interface connected to a new Graph window, enter a start state in the student interface for the problem to be solved. For example, in the Fraction Addition student interface, you might enter the values for the two given fractions. When you are done, select Graph &gt; Create Start State. When prompted, enter a name for the start state node to create the top-level node for your graph.

4.  For an Example-tracing tutor, you should demonstrate the solution steps for the problem. See [Example-tracing Tutors](#using_CTAT-example-tracing) for more information on building an Example-tracing tutor.

    For a Cognitive Tutor, you will examine working memory, modifying it if necessary, and write production rules. See [section\_title](#cog_tutor-jess) for more information on building a Cognitive Tutor.

**Tutorials.**

If you are new to building tutors with CTAT, you may want to explore the example-based [tutorials](http://ctat.pact.cs.cmu.edu/tutorials/) on the CTAT web site.

To create a new student interface for your tutor, you will work in either the Eclipse IDE, an HTML editor, or the Flash IDE. When you would like to add behavior to the tutor, you will launch both the student interface and the CTAT program as described [above](#getting_started).

> **Note**
>
> When creating a Java-language student interface, you can run the student interface from the Eclipse IDE, which will automatically open both the student interface and CTAT for Java. This process is covered in the tutorial ["Building a student interface for fraction addition"](http://ctat.pact.cs.cmu.edu/tutorials/3.1/java-building_a_student_interface).

Working with Behavior Graph (BRD) Files
---------------------------------------

A problem for a student to solve is described in a behavior recorder data file, or BRD file. It describes the initial state of the problem (also known as the "start state" or the problem statement) that defines the problem; the initial state is stored in the top-level node of the graph. The BRD file also describes the steps students should take (or shouldn't take) as links in a node-link graph. Links in the graph represent actions that can be taken by the student or the tutor (in the case of a tutor-performed action). Nodes in the graph represent stopping points between actions; they store no information about problem-solving. In addition, it describes the graph properties that control behavior such as whether or not to show hints and other feedback to the student.

[section\_title](#link_types) describes the different link types represented in a behavior graph. [section\_title](#navigating_a_brd) explains how to navigate a behavior graph.

### Behavior Graph Options

CTAT provides a number of options that affect Example-tracing tutor behavior for a single behavior graph (BRD) file. For a given graph, each option is either true (checked) or false (unchecked).

Click the Graph menu from the menu bar.

Toggle one of the graph options by selecting it from the bottom of the menu.

These settings are stored as properties of graph in the BRD file, and therefore affect the current graph only. The available behavior graph options are defined in [section\_title](#global_prefs.behavior_graph).

### Link Types

A link can represent one of four different action types: 'correct', 'incorrect', 'suboptimal', and 'incorrect, but not modeled'. These terms are defined below.

Correct Action  
A preferred, correct action. This type of link is traversed when matched with a student's action. A correct action link can have feedback associated with it that is displayed to the student when the link is matched; it can also have a variable number of hints that are displayed sequentially when the student requests a hint. Visual feedback to the student is commonly a green outline or green text on the component specified as the selection of the correct action.

Incorrect Action (Bug)  
An incorrect action. This type of link is not traversed when matched. As one cannot progress 'through' an incorrect action link, it is not possible to have links beyond an incorrect action link. This type of link can have a variable number of 'buggy' messages that are displayed to the student when they perform the incorrect action specified on the link. Visual feedback to the student is commonly a red outline or red text on the component specified as the selection of the incorrect action.

Suboptimal Action (Fireable Bug)  
A correct action that is suboptimal. Unlike the incorrect action link, a suboptimal action link is traversed when performed; a student can travel down a 'suboptimal path'. This type of link can have a variable number of 'buggy' messages that are displayed to the student when they perform the action specified on the link. Visual feedback to the student is commonly a red outline or red text on the component specified as the selection of the suboptimal action.

Incorrect Action not in Model (Untraceable Error)  
An incorrect action that is not modeled by the cognitive model. This type of link is used to identify errors that should not be traced by Jess, the rule engine used in Cognitive Tutor (Jess) mode, when running an automated test with the graph (ie, Test Cognitive Model on All Steps).

### Navigating a Behavior Graph (BRD) in the Behavior Recorder

As you create links and nodes in the graph, you may want to jump to a particular state in a problem, or walk through a path of problem-solving steps. As you do so, the student interface will update to show the current state.

Click the node in the graph corresponding to the desired state. If you're not sure which node corresponds to a state, click it and view the student interface. The student interface updates to reflect the current state.

> **Tip**
>
> Rename nodes in the graph with descriptive titles so that they better describe the problem's state. To rename a node, Right-click (Windows) or <span class="keycombo"> +Control+ +Click+ </span> (Mac) the node and select Rename. Then enter a new name for the node.

Press <span class="keycombo"> +Control+ +1+ </span> with the Behavior Recorder as the currently focused window, or select Graph&gt;Jump to Start State.

Click the node in the behavior graph representing the starting state from which you'd like to start the sequence.

Press <span class="keycombo"> +Alt+ +Down Arrow+ </span> to walk forward on the preferred path. The currently selected node in the graph updates with each step, as does the student interface.

Press <span class="keycombo"> +Alt+ +Left Arrow+ </span> with the Behavior Recorder as the currently focused window, or select Graph&gt;Retract Last Step. The Behavior Recorder retracts the last step.

Example-tracing Tutors
----------------------

This section will walk you through the main phases of authoring an Example-tracing Tutor with CTAT. For a full, example-based tutorial, see the [tutorials section](http://ctat.pact.cs.cmu.edu/index.php?id=tutorials) of the CTAT web site.

There are four main phases for authoring an Example-tracing tutor:

1.  *[Demonstrate](#demonstrate_detail)*: in the student interface, define the initial problem state and demonstrate examples of correct and incorrect behavior for each problem for which students will be tutored. Alternate ways of solving a problem are recorded as separate paths in the graph.

2.  *[Generalize](#generalize)*: define ways in which the problem graph can recognize a broader range of behavior. Methods for this include specifying ordering constraints so that students can solve a problem in orders other than the one in which the problem was demonstrated; enhancing 'matching' to generalize the conditions under which a demonstrated step is matched; and marking certain steps (links) in the graph as optional.

3.  *[Annotate](#annotate)*: define hints for correct student actions, feedback for student errors, and success messages for correct actions. Associate knowledge components, pieces of acquired knowledge, with steps in the graph, and view a knowledge component matrix of knowledge component occurrence by problem.

4.  *[Test](#test)*: use the tutor, playing the role of student attempting to solve the problem. If possible, field the tutor with a user or number of users to get feedback early and often.

> **Note**
>
> When working with an Example-tracing tutor, set Tutor Type to Example-tracing Tutor.

### Demonstrate

Authoring a single problem is done by demonstrating (performing) problem-solving actions. During this phase of authoring, you will commonly have the graph showing in CTAT along with a student interface with which you'll interact.

Select File &gt; New Graph.

Set Author Mode to Set Start State.

In the student interface, enter values and/or manipulate the interface to represent the starting state for that problem.

Select Graph &gt; Set Start State.

After creating a start state for the problem, you can demonstrate problem-solving steps.

Set Author Mode to Demonstrate.

Interact with the student interface. Each action will be recorded as a step in the behavior graph displayed in the graph window.

Right-click (Windows) or <span class="keycombo"> +Control+ +Click+ </span> (Mac) on a state in the behavior graph that represents a point in the problem where the student should start working.

Select Start State. This state, as it appears in the student interface, will be the state the student sees when they start the problem.

> **Note**
>
> Setting a state other than the first state in the graph to be the "start state" can be used to provide partially worked problems or to execute untutored steps that modify the student interface. (See [section\_title](#tool-performed_actions) for more on defining untutored steps.)

Generally, you will demonstrate a preferred, correct solution path, and revisit states in the graph to add common student misconceptions in the form of both incorrect and suboptimal actions, as well as alternative correct paths. To jump to a state in the graph, click the state node.

> **Note**
>
> When demonstrating steps, links are always added to the current state (the state in the graph with the bold text and outline).

When in Demonstrate mode, all steps are initially created as Correct Action links. To mark an action as incorrect or suboptimal, right-click the link's label and select an option from the menu Change Action Type.

The last step of a demonstration should be a done step, that is, a step where the student signals completion of the problem by pressing a Done button.

Save your graph by selecting File &gt; Save Graph As.

### Generalize

You can generalize a complete graph to account for various problem-solving strategies, as well as a varieties of student input and step order. By generalizing, you're adding flexibility to a single graph structure to allow for a greater variety of student behavior.

Generalizing a behavior graph enables you to:

-   Specify a range or set of student input values to match on a given step;

-   Enable the tutor to perform some steps;

-   Constrain the order in which steps should be performed by the student.

#### Input Matching

In an Example-tracing Tutor, each action that a student performs is compared by the tutor against the set of potential actions described in the graph. Specifically, the tutor compares the student's 'selection' (widget), 'action' (interaction type), and 'input' (entered value) with those on the links of the graph. Whether this comparison is against all links in the graph or a specific subset of links depends on the graph's ordering constraints (see [section\_title](#link_groups_and_ordering_constraints)).

You commonly edit student-input matching to match a wider range of student input (i.e, beyond the input you demonstrated), but you can also generalize matching on widget selection and action.

Double-click a link's label in the graph.

![Edit Student Input Matching dialog](images/edit_student_input_matching.png)

When CTAT compares a student action with that defined on a link, it can do so precisely (an exact match), or by another method (eg, a regular expression, range, wildcard, or any value). The type of comparison is specified on each link in the graph. By default, the type of comparison is an 'exact' match. Other types of input matching can be specified for a link:

Exact Match  
The default matching type. Requires that the student's selection, action, and input match exactly with that specified on the link.

Any Match  
Any input value for the specified selection and action is considered a match.

Range Match  
A value within the specified numeric range is considered a match. Includes the minimum and maximum values (eg, 0-100 would match inputs of 0, 2, 10.12, or 100).

Wildcard Match  
A value that matches the wildcard pattern is considered a match. A wildcard \* denotes any number of characters. Special characters such as {, \\, or & should be avoidedâ€”for these, use a regular expression match. A wildcard expression can be used for selection, action, and/or input.

Example 1: "\*\_text" would match "\_text", "this\_text", or "123abc\_text".

Example 2: "abc\*xyz" would match "abcxyz", or "abc123xyz".

Regular Expression Match  
A value that matches the regular expression is considered a match. Uses the Java regular expression engine. A regular expression can be used for selection, action, and/or input. Regular expression matching is the most powerful type of matching in CTAT.

Below are six examples that illustrate some of the regular expression conventions. For a complete reference and tutorial, see [Sun's Java Regular Expression Lesson](http://java.sun.com/docs/books/tutorial/essential/regex/).

Example 1: The regular expression `^cat$` would match 'cat', but not 'a cat', 'cat one', or 'Cat'; the '^' character specifies beginning of a line, and '$' specifies end of a line.

Example 2: The regular expression `animal.` would match 'animals' or animale', but not 'animal' or 'animales'; the '.' character represents any single character.

Example 3: The regular expression `[THK]im` would match 'Tim', 'Him', or 'Kim', but not 'Jim'; any single character from the set of characters between the square brackets can be used in the match.

Example 4: The regular expression `a{3}` would match 'aaa' or 'aaaaaa' (it would match this twice), but not 'aa'; the number between the braces specifies the number of times the preceding character must occur to match.

Example 5: The regular expression `.*hello` would match 'hi hello', 'xhello', or 'hello'; the '\*' character represents zero or more occurrences of the preceding character, and '.' represents any character.

Example 6: The regular expression `\d\w\W` would match '0z!' or '09@', but not 'b1+' or '4!!'; \\d represents a digit (0-9), \\w represents a word character (a-zA-Z\_0-9), and \\W represents a non-word character.

Formula Match  
An expression that can calculate a value (or set of values) used to test against the student's input. (see [???](#formulas))

#### Student- and Tutor-Performed Actions

Steps in a behavior graph can be either *student-performed* (steps the student should perform) or *tutor-performed* (steps that the tutor itself should perform). While a student-performed step specifies behavior the student should perform while using the tutor, a tutor-performed step specifies an action that the tutor software will perform on the interface. Tutor-performed steps are therefore powerful links that can be used to complete problem-solving steps, make changes to the student interface such as hiding or showing a widget, or perform other actions that you specify.

By default, demonstrated steps are stored in the behavior graph as correct steps that a student should perform when using the tutor. Steps such as these have an *actor* of student; that is, they are performed by the student. For steps where the tutor performs the step, the actor is the tutor itselfâ€”a tutor-performed action.

*Create a new link* (optional) - while in Demonstrate mode, demonstrate a step in the student interface. For steps that cannot be demonstrated (e.g., hiding an interface widget), create a blank step in the graph by right-clicking a node in the graph and choosing Add Blank Step.

Right-click (Windows) or <span class="keycombo"> +Control+ +Click+ </span> (Mac) on the action label of the link in the graph for which you'd like to specify a tutor-performed action.

Select Edit Student Input Matching.

To the right of Actor, select Tutor (see [figure\_title](#edit_sai-tutor)).

![Specifying a tutor-performed action](images/edit_sai-tutor.png)

> **Note**
>
> A tutor-performed action (TPA) can be evaluated or unevaluated. An evaluated TPA is performed by the tutor as if the student performed the step, while an unevaluated TPA means that the tutor will perform the step but will not evaluate the specified input or lock the widget. Use unevaluated TPAs for steps that cannot be demonstrated, such as hiding, locking and highlighting widgets, and for configuring the initial settings of a component (e.g., CTATNumberLine) at the beginning of a problem. Tutor-performed actions can only be specified for links where the matching type is Exact Match.

A tutor-performed action link in a graph is activated by the tutor whenever the state before the tutor-performed link becomes the current state. In an ordered group of links, this process is intuitive: when the state preceding the tutor-performed action link becomes the current state, the tutor-performed action link is then activated. Slightly less intuitive is that this criterionâ€”that a state with a single outgoing tutor-performed action link becomes the current stateâ€”applies for unordered groups of links as well (see [section\_title](#link_groups_and_ordering_constraints) below).

#### Ordering Constraints

In a tutorable activity, you may want to specify which problem-solving steps come before other steps. In what order (if any) should the correct steps be completed by the student?

You can specify ordering constraints in CTAT by grouping steps, and specifying whether each group of steps can be completed in any order or sequential order. In addition, you can nest groups of steps. Using these basic tools, you can construct complex step-ordering constraints in your tutor.

The most basic example of an ordering constraint is when all steps in a problem or activity make up a single group of steps and that group is either [*ordered* or *unordered*](#ordered_or_unordered_group). When you create a new behavior graph, all steps are considered part of this group by default.

Display both the Group Editor and Group Creator windows by selecting them each from the menu Windows &gt; Show Window.

![The Group Editor and Group Creator windows](images/group_windows-highlighted.png)

Select links from the behavior graph by holding CTRL or SHIFT and clicking each of the links (the arrows). (Alternatively, you can click and drag to draw a bounding box around the desired links.)

In the Group Creator, click Create Group. Enter a name for your group.

Traversal Count (optional)

In the Group Editor, select the group to modify.

Select links in the behavior graph to add or remove.

In the Group Creator, click Add/Remove Links.

In the Group Editor, you can also rename a group, delete a group, or choose whether its should be visualized in the behavior graph (Displayed On Graph).

> **Note**
>
> Deleting a group places its links in the group above it; it does not delete steps from the behavior graph.

A group of steps is either ordered or unordered.

Ordered  
The student has to perform the entire series of steps in the order they appear in the graph, from the start state node toward the final "done" step, for the problem-solving behavior to be considered correct.

Unordered  
The student can perform the steps in any order for the behavior to be considered correct.

Ordered and unordered groups are visualized in the current behavior graph as rectangles and ovals, respectively.

![Behavior graph visualization of ordering constraints on groups of steps](images/groups-boxes.png)

A group of steps is either "reenterable" or "not reenterable". "Reenterable" means that once the student starts working on a step in the group, the student may "leave" that group of steps to work on others, returning to it (reentering it) later. If a group is "not reenterable", the student *must* complete that group of steps once she starts it.

Another way of thinking about "not reenterable" is the phrase "you start, you finish": if you start working on this group of steps, you have to finish working on all if them before you can move on.

Experiment with ordering constraints in your tutor, modifying the ordered/unordered and "reenterable" settings for each group.

Try combining ordering constraints with [optional steps](#optional_steps), [formulas](#formulas), and/or other types of [student-input matching](#input_matching).

#### Optional Steps and Minimum/Maximum Traversals

You can set a mimum and/or maximum number of a times a step should be performed by a student. CTAT refers to these events as "traversals"â€•that is, a successful match, by the tutor, on a student's action.

By default, the minimum and maximum traversals for a step are both set to "1": the student should perform the step once, but not more than once. You can use this feature to designate a step as optional by setting its minimum required traversals to "0".

Minimum and maximum traversals can be set on any correct or suboptimal-action step in an example-tracing tutor.

Click a link's action label in a behavior graph and select Set min/max traversals.

Modify the values and press Ok.

Test your tutor to see if the change has the desired effect on your tutor's behavior.

### Annotate

#### Hints

When a student requests a hint, the first (top-level) hint from the relevant link is displayed. A link can have multiple levels of hints, where each successive hint request by the student displays the next level of hint.

> **Tip**
>
> The last hint is commonly a 'bottom-out' hint, a hint that informs the student of the correct answer so that they can continue. This approach, however, can facilitate students 'gaming' of the tutoring system by clicking through to the final hint for each step of the problem.

> **Note**
>
> Only correct action links can have hints associated with them. If you switch the action type of a correct action link to one of the other types, you will be prompted to choose what to do with the existing hintsâ€”you can convert them to buggy (error) messages or remove them from the link.

Click a correct action link in the Behavior Recorder.

Select Edit Hint and Success Messages.

Enter hints into the hint message text areas. Alternatively, you can copy hints from another link or rule by selecting the link or rule name from the combo boxes at the bottom of the Edit Hint and Success Messages dialog box.

(Optional) Click Add Hint Level to define more than three levels of hints.

Click Done.

![Edit Hint and Success Messages dialog](images/edit_hint_and_success_messages.png)

#### Feedback

Feedback for a student action can be specified on all types of links. It is given after a student action is evaluated by the tutor.

For correct action links, feedback is a success message. For an incorrect or suboptimal action, feedback is an error ("buggy") message.

Click a correct action link in the Behavior Recorder.

Select Edit Hint and Success Messages.

Click More Options.

Enter a success message in the Please Edit Success Message text area.

(Optional) Choose whether or not the success message should be copied to links with a) the same selection/action/input, and/or b) the same production rule.

Click Done.

Click an incorrect or suboptimal action link in the Behavior Recorder.

Select Edit Bug Message.

Enter a buggy (error) message in the text area of the dialog box. Alternatively, you can copy the buggy message from another link in the graph by selecting the link's description from the combo box.

(Optional) Choose whether or not to copy the buggy message to all links with the same selection/action/input.

Click OK.

![Edit buggy message dialog](images/edit_buggy_message.png)

#### Skills

Each link on a behavior graph can have any number of skill labels associated with it. A skill label is a tag used to describe a piece of acquired knowledge that is associated with a step (link) in the graph. When applied consistently to steps in a problem, skill labels facilitate many types of analysis on the data generated by student use of the tutor. Such analysis based on knowledge components can be accomplished using the [PSLC DataShop](https://pslcdatashop.web.cmu.edu/), a web application that facilitates learning science research through advanced reports and queries. Using the DataShop, you can easily produce learning curves and other reports from log data coded with knowledge component labels.

To collect this data for later analysis, logging must be turned on for the tutor. See [Logging](#logging) for instructions on configuring and enabling logging, including logging to the PSLC DataShop.

> **Note**
>
> If Knowledge Component labels are not visible in the graph, click Graph &gt; Show Skill Labels.

Single-click the default skill ('unnamed') or another existing skill that you'd like to change.

Select Edit Skill Name.

In the Edit Skill Name dialog (figure below), enter a new skill name in the combo box or select an existing skill name from the drop-down menu.

(Optional) Enter a new skill set name or select an existing one from the drop-down menu.

Click OK.

![Edit Skill Name](images/edit_skill_name_gui.png)

Single-click the knowledge component that you'd like to disassociate from the step.

Select Delete Skill Name from Link. You'll be asked whether or not you'd like to delete the skill name.

Click Yes to remove the skill name from the link; to leave the skill association as is, click No.

With knowledge component labels applied, you can view a matrix of knowledge component usage by problem.

Select Windows &gt; Skill Matrix.

Select a directory containing problems to scan.

Click Open to view the skill matrix for the problems you've selected.

The Skill Matrix (pictured below) shows problem names vertically along the left-hand side of the table and skill names horizontally across the top. As skill names are often long, shortened identifiers are used (S1, S2 ...) to represent skills; these are defined below the table. The numbers in the table are counts of the number of times each skill appears in each problem.

![Skill Matrix (Knowledge Component Matrix)](images/skill_matrix.png)

### Test

At any time during tutor authoring, you can test the behavior of your Example-tracing tutor. To do so, make sure the Tutor Type is set to Example-tracing Tutor and Author Mode is Test Tutor (see [figure\_title](#e-t_t-t) below).

![Tutor Type and Author Mode for testing an Example-tracing Tutor](images/et-tt.png)

In this mode, you can use the tutor, playing the role of a student attempting to solve a problem. Feedback, hints, and other messages will be enabled.

To jump to a state of the problemâ€”partially solved, for exampleâ€”click a node in the behavior graph. The student interface will update to reflect that state. You can then continue testing the tutor from that state.

To reset the problem, click on the start state of the behavior graph (the first node in the graph).

Changing the tutor's feedback and hint messages can be done while in Test Tutor mode. To demonstrate new behavior for the problem, you will need to switch to Demonstrate mode

Cognitive Tutors (Jess)
-----------------------

This section describes the files that form a cognitive model and tutor, and the programming and debugging tools available in CTAT for working with a cognitive tutor.

### Files and file types

Besides the student interface, a CTAT cognitive tutor problem consists of the following required files:

-   [`productionRules.pr`](#pr_file): the production rules file; contains Jess production rules, each defined using the `(defrule)`construct.

-   `wmeTypes.clp`: the Jess templates file; contains the templates available in working memory, each defined using the `(deftemplate)` construct; can be generated by CTAT for the currently loaded student interface and behavior graph.

-   `[problem-name].wme`: the Jess facts file for the named behavior graph (BRD); contains an initial representation of working memory for the problem; can be generated by CTAT for the currently loaded student interface and behavior graph.

-   [`[problem-name].brd`](#cog_tutor_brd): the behavior graph for the problem; need only contain a start state node that describes the initial state of the problem: for tutoring, a full problem-solving graph is superfluousâ€”the tutoring is provided by the model-tracing algorithmâ€”but such a graph can be used for semi-automated testing and problem state navigation.

#### Production Rules file

The production rules file, `productionRules.pr`, contains the Jess production rules that model student procedural knowledge and misconceptions.

Jess functions are typically defined at the top of the production rules file so that production rules can use them. Alternatively, functions can be defined in the Jess templates file, or in a separate file which is referenced via a `(require*)` function that appears at the bottom of the templates file. See the Jess manual for more on the `require*` function and its reciprocal function, `provide`.

CTAT loads the production rules file whenever a new behavior graph is loaded, or when the start state of a loaded behavior graph is clicked. You can also load the production rules file at any time while in CTAT.

Click Cognitive Model &gt; Load Production Rules, or press CTRL L on the keyboard.

#### Jess Templates file (.CLP)

The templates file, `wmeTypes.clp`, contains definitions of Jess templates. A template in Jess is a description of a fact type. Every fact in working memory has a template. See the [Jess reference documentation on templates](http://herzberg.ca.sandia.gov/jess/docs/70/memory.html#templates) for more on this construct.

CTAT loads this file when a behavior graph is loaded; or when the start state of a behavior graph is loaded.

The templates file typically ends with the following line to notify CTAT that Jess templates have been parsed:

    (provide wmeTypes)

CTAT creates an initial set of Jess templates for you to use. See [section\_title](#wme_editor.wme_contents) for more information.

#### Jess Facts file (.WME)

The facts file contains the Jess facts that make up working memory for a given problem. CTAT loads this file (if it exists) when a behavior graph is loaded; otherwise, CTAT creates facts based on the current student interface. See [section\_title](#wme_editor.wme_contents) for more information on this process.

One facts file (with file extension .WME) should exist for each behavior graph (with file extension .BRD).

> **Note**
>
> The facts file must have the same name as the behavior graph file (less the filename extension difference) for CTAT to load it.

The facts file typically begins with the following line to specify to CTAT the templates file to read:

    (require* wmeTypes "wmeTypes.clp")

#### Behavior Graph file

The behavior graph is the file that represents the starting state of a problem, and, optionally, the correct and incorrect steps that comprise student problem-solving behavior for that problem.

In a cognitive tutor (Jess), the start state of the behavior graph is the only required node: the start state provides the initialization information necessary for CTAT to create a Jess representation of the problem. Tutoring is provided to the student based on the cognitive model and model-tracing algorithm; therefore, no other graph information is required. A complete behavior graph, however, can be used for [semi-automated testing](#behavior_recorder).

### Cognitive Tutor (Jess) Tools

CTAT provides a number of tools for planning, testing, and debugging cognitive models authored in Jess. These tools are:

-   [Behavior Recorder](#behavior_recorder): supports planning and testing cognitive models.

-   [Working Memory (WME) Editor](#working_memory_editor): used for cognitive model development; allows an author to inspect and modify the contents of the cognitive model's 'working memory'.

-   [Conflict Tree](#conflict_tree): debugging tool that provides information on activation paths explored by the model-tracing algorithm, including partial activations; displays the rule-predicted and observed selection, action, input values.

-   [Why Not?](#why_not): launched from the Conflict Tree; debugging tool that provides detailed information on rule activations and partial activations by displaying the values of variables referenced in the rule; includes an embedded Working Memory (WME) Editor for examining the values of working memory slots and facts.

-   [Jess Console](#jess_console): command line for interacting directly with the Jess interpreter; helpful for carrying out debugging strategies not directly supported by CTAT.

Other features:

-   [Breakpoints](#breakpoints)

-   Production rule editing in Eclipse

-   [Automated testing of a production model with the Behavior Recorder](#testing_with_the_br)

-   [Auto-generation of initial working memory contents](#wme_editor.wme_contents)

#### Behavior Recorder

In addition to helping you to construct an Example-tracing Tutor, the Behavior Recorder can aid in cognitive model planning, development, and testing.

As a planning tool, the Behavior Recorder allows you to:

-   map the solution space, or the realm of student behavior for which the cognitive model should account; and

-   associate knowledge components with steps in the graph, which provides an idea of the quantity and quality of skills to be modeled as production rules.

As a testing tool, the Behavior Recorder allows you to:

-   perform semi-automated regression testing by checking a cognitive model against all states of the behavior graph; and

-   jump to states in the graph, moving both working memory and the student interface to the recorded state.

##### Planning with the Behavior Recorder

Before developing your cognitive model, consider creating a few representative Example-tracing problems with the student interface you're planning to use for the cognitive tutor. These graphs can be used for planning and testing as described below.

Annotate the steps of a behavior graph using knowledge component labels. By labelling the steps in the graph, you are performing a form of cognitive task analysis; you are determining how the overall problem-solving skill breaks down into smaller knowledge components. These knowledge components are also likely to be formalized as production rules you will write, with each knowledge component corresponding to a production rule. By annotating the graph with knowledge component labels, you've identified the set of skills for which your model must account. (See [section\_title](#knowledge_components) for more on creating knowledge component labels and viewing a knowledge component matrix.)

##### Testing with the Behavior Recorder

Behavior graphs can also serve as test cases for a cognitive model. In this way, a behavior graph is a specification for how the model should behave on the steps of the problem.

Load the behavior graph into the Behavior Recorder (File &gt; Open Graph).

Check that the cognitive model has loaded by entering the command `(rules)` in the Jess Console. The console should print the names of your production rules and end with a count of the total number of rules.

Select Cognitive Model &gt; Test Cognitive Model on All Steps, or press <span class="keycombo"> +CTRL+ +T+ </span>.

Two indicators will appear notifying you of the results of the test. The first is the test report window (shown below).

![Production Model Test Report Window](images/prod_model_test_report.png)

This report describes the results of a comparison between the graph's specification of correctness for an ordered list of steps and the model-tracing algorithm's evaluation of that same list of steps. Here, the term 'step' refers to a student action (technically represented by a selection-action-input triple).

The test operates by first determining the possible paths (or path) from start state to done state, the last state of the graph. For each of these paths, the model-tracing algorithm traces the path to each step, and presents its evaluation (incorrect, correct) to the test. The test compares the link type in the graph to the results of the model-tracing algorithm's trace. A comparison is *consistent* if the link type defined in the graph matches the evaluation by the model-tracer; it is *inconsistent* if the two do not match, or if a state in the graph is unreachable by the model-tracing algorithm. A state is unreachable if it appears beyond a buggy (incorrect action) link in the graphâ€”a step by the model-tracing algorithm not present in the graphâ€”or if appears in the graph but is not traced by the model-tracing algorithm.

The report also references *good* and *bad* changes. As the report indicates, a 'good' change is from inconsistent to consistent; a 'bad' change is from consistent to inconsist. This comparison is presented if the Test Cognitive Model on All Steps command has been run previously during the authoring session. Typically, you run the test and upon finding inconsistencies, modify the production rules and run the test again.

The second indicator is color changes to the links in the behavior graph. A green link indicates a consistent comparison, while a red link indicates an inconsistent comparison.

Select Cognitive Model &gt; Reset Link Colors.

Lastly, the Behavior Recorder allows you to jump to recorded states, moving both working memory and the student interface to the desired state. To jump to a recorded state, click the desired state in the behavior graph. Note the updates to the student interface, to the working memory window, and to the conflict tree as the cognitive model is traced against the steps outlined in the graph.

#### Working Memory (WME) Editor

The working memory (WME) editor allows you to inspect and modify a cognitive model's working memory at any time. At any given state of a problem, the templates and facts shown in the WME Editor reflect the contents of working memory *after* the step is model-traced.

> **Tip**
>
> Don't see the Working Memory (WME) Editor? Show it by selecting Windows &gt; Show Window &gt; WME Editor.

![Working Memory (WME) Editor](images/wme_editor.png)

##### Initial working memory contents

When you create or enter the start state of a problem, CTAT determines the contents of working memory and displays the results in the Working Memory (WME) Editor.

CTAT determines the intial contents of working memory in one of two ways: if a .WME file (with same name as the problem) and/or a `wmeTypes.CLP` file exist, CTAT will parse them and display working memory contents in the WME Editor. If either of these files is missing, CTAT uses templates and facts that it has generated for the given problem. This generated content is based on the widgets or components in the student interface at the time you create the problem start state.

> **Note**
>
> Initial working memory contents are generated for CTAT student interfaces only.

Working memory generated by CTAT contains:

-   a Jess template for each widget or component class (type) in the student interface;

-   a Jess fact for each widget or component in the student interface;

-   a Jess template that represents the problem;

-   a single Jess fact of type problem, described below.

The problem fact contains the following:

-   `(slot name)`: a name of the problem. The default is the name of the start state of the problem.

-   `(multislot interface-elements)`: contains references to interface-element facts. By default, includes references to all facts that represent interface elements in the student interface, including the 'Done' and 'Hint' buttons.

-   `(multislot subgoals)`: can be used to maintain references to goal facts. Empty by default.

-   `(slot done)`: can be used by the done rule to access a value that is stored there when the problem is completed. Empty by default.

-   `(slot description)`: a description of the problem. Empty by default.

> **Tip**
>
> It's often useful to use the initial working memory representation created by CTAT as a starting point for your cognitive model. This initial structure is typically expanded to account for non-visual structures or more complex facts (eg, facts composed of other facts). To do so, first [save the facts and templates](#saving_wme) to files for editing. (The initial working memory contents are not saved to file, but loaded into working memory.)

> **Tip**
>
> In Jess, it is also possible to match interface and subgoal facts directly, without using the problem fact.

You can modify working memory using the Working Memory (WME) Editor. We recommend, however, that you first save the initial working memory representation created by CTAT, and make any changes to working memory in the problem WME file and wmeTypes.CLP templates file.

Right-click (Windows) or CTRL+click (Mac) anywhere in the Working Memory (WME) Editor's list of templates and facts.

Select New Template.

Single-click the template that you'd like to rename.

Enter a new name in the text field to the right of the world 'Template:'.

Press the Enter key. The template listed in working memory will update to reflect the new name.

Right-click (Windows) or CTRL+click (Mac) the template for which your new fact will be a member.

Select New Fact.

> **Caution**
>
> Changing a fact's Slot or Type value may have unexpected effects as slot and type are attributes defined by the *template*, not the fact. We recommend that you edit and save the templates or even the initial set of facts, but leave CTAT to manage the facts of a tutor problem.

Single-click the fact in working memory that you'd like to edit.

Enter a new value in the Slot Value column.

Press the Enter key.

Use the commands below to save working memory.

> **Caution**
>
> Executing Save Jess Templates will save a Jess templates file named `wmeTypes.clp`, overwriting (if it exists) the current `wmeTypes.clp` file in the cognitive model folder. If you wish to preserve the existing `wmeTypes.clp` file, create a copy in another directory or rename the file before executing this command.

Select File &gt; Save Jess Templates.

> **Caution**
>
> Only save facts when you are in the start state of the problem. If you save facts while in a different state, the student interface may become out of sync with the working memory representation. This is because the saved facts file is automatically loaded when CTAT enters the start state. If the working memory contents describe a partially completed problem, they won't match the student interface's description of the start state of the problem, which is stored in the behavior graph.

Select File &gt; Save Jess Facts.

#### Conflict Tree

The Conflict Tree is a debugging tool that shows you which rules correctly predicted the student's selection/action/input (S/A/I) and which rules fired, but only partially activated. Its purpose is to show the space of rules that were explored by the production system interpreter as it tried to find a "chain" or "path" of rules that correctly predicted the S/A/I. This space is always in the form of a tree.

The Conflict Tree displays rule activations in terms of 'chains' of rules formed during the model trace. In Jess model tracing, a chain is a point in the model-tracing search where the effects of one rule's activation to working memory cause another rule to fire. The chaining point is represented by a folder icon in the tree.

In addition, the Conflict Tree is the launching point for 'Why Not?' inquiries (e.g., 'I see that a rule did not fire at all, but why not?').

For a rule that predicts student S/A/I (via the test-SAI function on the right-hand side of the rule), the results of that prediction are shown to the left of the rule name in the columns S, A, and I. A green checkmark indicates that the selection, action or input was predicted correctly. A red X signifies that the selection, action or input was not predicted correctly. As soon as the production engine encounters a rule activation where the left-hand side (LHS) matches the asserted facts and the selection/action/input (S/A/I) were all correctly predicted, it fires that rule and stops in that state. Hence an entry in the conflict tree having three green checkmarks signifies the rule activation that fired and ended a successful model-tracing search for the student's action; the production engine's current state should reflect the actions of that rule's RHS.

Click in any of the S, A, or I columns of the row displaying the production rule name you're interested in.

A window will appear similar to the one depicted below. The first row shows values predicted by the production rule; the second row shows actual values observed in the student interface and performed by either the student or author.

![Conflict Tree: Rule's predicted SAI vs. student's actual SAI](images/sai_predicted-observed.png)

A rule can be in any of the following states at a given point in Conflict Tree:

Disabled  
This applies only to buggy rules during that part of the search where the tools are only trying for a successful match, when the buggy rules are actually removed using the rule engine's undefrule command.

Not Activated  
The LHS did not match.

Activated, But Not Fired  
The LHS matched, but the search ended before model-tracing algorithm reached this rule.This can be confusing at first because these rule activations do not show up in the Conflict Tree, but you will see them when you do a Why Not? and it will say "LHS matched successfully"

Fired, Chained  
The LHS matched and CTAT fired the rule, but its RHS did not generate a complete prediction for the student's S/A/I. If a partial prediction was made, it was correct; after one of these rule firings, it "chains" (a term inherited from TDK) â€” that is, they descend one more level in the search. Depending on the result of that search, we distinguish between the following two types.

Fired, Chained, Kept  
The search is successful and the results of the rule's firing (i.e., the changes it made to working memory) are kept.

Fired, Chained, Undone  
The search fails at a lower level and the effects of the rule's firing are undone (i.e., working memory changes are reverted).

Fired but Incorrect S/A/I prediction  
CTAT has to undo the effects of this rule's firing since the S/A/I prediction was incorrect.

Fired, Correct and Complete S/A/I Prediction  
This ends the search. The effect of the rules firing is kept.

The Conflict Tree distinguishes only Not Activated ("Failure to match LHS"), Activated But Not Fired ("SUCCESSFUL MATCH OF THE LHS"), Fired But Incorrect S/A/I prediction ("Failed to Match SAI"), and Fired, Correct and Complete S/A/I Prediction.

> **Note**
>
> -   A rule can be in a different state at different levels in the tree. In the addition tutor, the rule must-carry is Not Activated at the top but may be Fired, Correct and Complete S/A/I Prediction at the bottom of the tree.
>
> -   There can be multiple activations for a rule at a single node. These correspond to multiple different fact combinations that matched the rule's LHS.
>
> -   Just because a rule fires successfully does not mean the rule is correct. A rule may evaluate successfully and fire but have a logic error in it.
>
> -   It is possible that rules at the beginning of a chain fire but rules at the end of the chain do not fire. In that case, you would get a window with rules shown in the Conflict Tree, but there would be no path of green rules from root to leaf node.
>
There are two ways tutor can fail to match what the student did:

-   CTAT finds no applicable rules, or it finds rules you expect will match working memory but do not (see Why Not? Window below).

-   Your rules did match working memory, but your predictions (as specified via test-SAI) did not correspond to student action. In other words, your rule matches working memoryâ€”the action you predicted would be appropriate at that momentâ€”but the student didn't take that action, so the student action doesn't match your production rule.

#### Why Not? Window

You may have a rule that was partially activated (i.e., an instance of a rule where a rule has some, but not all, of its conditions satisfied) or a rule that did not activate at all. In these cases, you may want to see more details concerning the match. Alternatively, you may want to explore the details of a matched rule (one depicted with three green checkmarks in the conflict tree). The Why Not? window provides further detail about each search node depicted in the Conflict Tree.

For a rule that partially or fully activated, click its name in the Conflict Tree. For a rule that did not activate at all, click the node labeled Chain, and select its name.

##### Interpreting the Why Not? Window

The top third of the Why Not? window ([figure\_title](#why_not-top)) displays the production rule that you're examining. Here, all variables are given a background color, which corresponds to the color used in the table below the rule definition ([figure\_title](#why_not-mid)).

If you hover over a variable in the top window with your mouse cursor, a tooltip will appear displaying the variable's value (in the case of a simple variable) or table of fact information (in the case of a fact reference). Simultaneously, a black outline will appear around the corresponding variable row in the middle area.

![Why Not? Window: rule definition](images/why_not_write_sum-top.png)

Partial Activations shows the various activation attempts by Jess. Each activation is an attempt to match the LHS of the rule with the facts in working memory; and all variables must be 'bound' (matched) to activate the rule. If all variables could not be bound for a given attempt, that attempt results in a partial activation. Green indicates that all variables were bound successfully; red indicates that some variables were not bound.

Click a partial activation in the list box on the left to see the alternate mappings; the variables table to the right will update to reflect the particular activation, as will the highlighting in the rule definition window above.

Of particular importance is the line to the right of Partial Activations (depicted in [figure\_title](#why_not-mid)). Below, this line reads 'LHS matched'. When you click on a partial activation, this line will update to reflect the first disparity in the comparison between the rule's LHS definition and working memory.

![Why Not? Window: variable values](images/why_not_write_sum-mid.png)

> **Note**
>
> You will often see more than one activation listed in Why Not? because the pattern-matching algorithm in the Jess rule engine almost always makes multiple attempts to bind variables, as it has to try different values for those variables.

In the bottom third of the Why Not? Window is an embedded read-only [Working Memory Editor](#working_memory_editor). Similar to the standard Working Memory Editor, it allows you to view the contents of working memory. In addition, it allows you to examine working memory *before* the rule fires or *after* the rule fires. You can switch between before and after states by clicking the radio buttons labeled Show Pre and Show Post.

#### Jess Console

The Jess console is a text window and command line for interacting directly with the Jess interpreter.

#### Breakpoints

You can define breakpoints for debugging a cognitive model. A breakpoint halts the pattern matching algorithm after the specified rule fires, and prevents the firing of more rules or changes to working memory.

When a breakpoint is encountered, a message will appear in the Jess console:

    Iteration: 1
      1. MAIN::determine-lcd
    Breakpoint on rule MAIN::determine-lcd reached. 
    Select "Resume" from the Cognitive Model menu to continue.

At this point, you can inspect working memory using the Working Memory (WME) Editor.

To resume model tracing, select Cognitive Model &gt; Resume.

Click Cognitive Model &gt; Set Breakpoints.

Select rule names on the left side of the Breakpoints window and use the &gt; button to add that breakpoint.

Remove breakpoints by selecting rule names on the right side of the Breakpoints window and use the &lt; button to remove that breakpoint.

Click Set to set the breakpoints.

Click Cognitive Model &gt; Clear Breakpoints.

![Defining Breakpoints](images/set_breakpoints.png)

### Writing Jess Production Rules

In a Cognitive Tutor, production rules in Jess model student procedural knowledge and misconceptions. A single rule can model either correct knowledge or a misconception, but not both.

#### Anatomy of a production rule

A production rule begins with the Jess construct `defrule`. For example:

    (defrule write-answer ...

In a single rule, a left-hand side (LHS) portion of the rule specifies a pattern to match against the contents of working memory. The right-hand side (RHS) portion of the rule specifies a function or functions to call when the LHS matches. This division is common to all Jess productions rules, not just rules in CTAT. The '=&gt;' symbol separates the LHS (above the '=&gt;') from the RHS (below the '=&gt;').

    (defrule add-first-column-no-carry
      ?problem <- (problem
        (interface-elements $? ?table $?)
        (subgoals ))
      ...
    =>
      (bind ?sum (+ ?num1 ?num2))
      (modify ?result (value ?sum))
      ...
    ) 

#### Naming a production rule

Rules that model correct knowledge can be named anything you'd like. Ideally, they should reflect the production the student is to learn. Some example production rule names:

-   `add-first-column-no-carry`

-   `determine-lcd`

-   `determine-reduction-factor`

Rules that model a student misconception, however, must be named with the text `bug+` (where "+" is any non-alphabetic character) or `buggy` at the beginning of the rule name. Some example incorrect, or buggy, production rule names:

-   `BUG-reduce-numerator`

-   `buggy-add-next-column-did-not-write-carry`

-   `buggy-done`

#### Predicting a student action

To predict an action that a student should take for a production rule to be fully activated, use the `predict-observable-action` function in the RHS of your production rule. The syntax of this function is:

    (predict-observable-action <selection> <action> <input> <matcherType>?)

&lt;matcherType&gt; is optional. If omitted, an exact match will be used.

This function can also be invoked more concisely as `(predict <selection> <action> <input>
          <matcherType>?)`.

`Predict` is a special Jess function provided by CTAT that limits whether or not a production rule can make changes to working memory. If predict returns falseâ€”if the student does not take the predicted actionâ€”then the rule will not modify working memory, the effects of other function calls on the RHS of that rule will be undone, and the student's input will be marked as incorrect. If predict returns trueâ€”if the model correctly predicts the student's actionâ€”then the rule will be allowed to make changes to working memory, and the student's input will be marked as correct.

You suspect that for a given production to be true, the student must enter the number '5' in the field called 'firstNum'. You'd call this function in the RHS of the rule as follows:

    (predict-observable-action firstNum UpdateTable 5)

In the above example, the &lt;matcherType&gt; argument is omitted.

A matcher is a type of comparison used when determining whether or not the student input matched the predicted input. When the matcherType argument is omitted, an 'exact' match will be used (ie, the predicted input must exactly match that entered by the student).

Other types of matching, defined in [section\_title](#input_matching), are specified by using one of the names below:

-   `AnyMatcher`

-   `ExactMatcher` (default when matcherType is omitted)

-   `RangeMatcher`

-   `RegexMatcher`

-   `WildcardMatcher`

As each matcher takes different input parameters, the syntax for each matcher in `(predict)` is slightly different:

-   `(predict <selection> <action>
                  <dummyInput> AnyMatcher)`

-   `(predict <selection> <action>
                  <input> ExactMatcher)`

-   `(predict <selection> <action> <input
                  minimum> <input maximum> RangeMatcher)`

-   `(predict <selection> <action>
                  <regular expression string for input>
                  RegexMatcher)`

-   `(predict <selection> <action> <input
                  containing wildcards> WildcardMatcher)`

An example of calling each matcher is shown below:

-   `(predict ?cell-name "UpdateTable" 999
                  AnyMatcher)`

-   `(predict ?cell-name "UpdateTable" 2
                  ExactMatcher)`

-   `(predict ?cell-name "UpdateTable" 12 14
                  RangeMatcher)`

-   `(predict ?cell-name "UpdateTable" "2[x,y,z]"
                  RegexMatcher)`

-   `(predict ?cell-name "UpdateTable" "The quick brown
                  fox * the lazy dog." WildcardMatcher)`

In addition, you can create your own matcher as a Jess function. For details and an example for defining a new matcher as a Jess function, see [section\_title](#writing_a_matcher_function).

(Predict) returns false or throws an exception to halt Rete, the Jess pattern matching algorithm, if the student's action doesn't match the function's three arguments.

Special arguments to (predict) are values `DONT-CARE` (matches any student value for this selection, action, or input element) and `NotSpecified` (skips a check of this selection, action, or input element).

#### Providing hints or feedback messages

To add one or more messages to the list of hint or feedback messages available to the student, use the `(construct-message)` function in the RHS of your production rule.

`(construct-message)` works by concatenating its arguments to form messages: square brackets (\[ \]) delimit one message from another.

Below, we add a sequence of four hint messages for the student who is stuck on this rule:

    (defrule done
     ?problem <- (problem (answer-fractions $? ?unreduced-answer $?))
        ?unreduced-answer <- (fraction (numerator ?num) (denominator ?denom))
     ?num <- (textField (value ?n&:(neq ?n nil)))
     ?denom <- (textField (value ?d&:(neq ?d nil)))
     (test (eq (gcd ?d ?n) 1))
    =>
    (predict done ButtonPressed -1)
        (construct-message
           [ Is there anything else to do?]
           [ If the greatest common divisor of a numerator and a denominator is 1, 
               then the fraction cannot be further reduced.]
           "[The greatest common divisor of " ?d " and " ?n " is 1.]"
           [ You are done. Press the done button.]
        )
    )

> **Note**
>
> To reference variables in the `construct-message` function (as in the example above), explicitly set the surrounding message text as a string by using double-quotes.

To create a feedback message for an incorrect action by the student, use the same syntax of (construct-message), but in a buggy rule.

> **Note**
>
> Parentheses in `construct-message` are problematic for model tracing in CTAT. To use parentheses, you must surround the text containing the parentheses with double quotes. For example:
>
>     (construct-message 
>         ["Start with the column on the right. (This 
>         is the 'ones' column.)" ])
>
>     (construct-message 
>         ["Move on to the" ?pos "column from the 
>         right. (This is the" ?col-name "column.)"])

#### Jess Resources

For more information on writing production rules in Jess, see [Chapter 6 "Making Your Own Rules"](http://herzberg.ca.sandia.gov/jess/docs/70/rules.html) of the official Jess language reference.

For documentation of existing Jess functions, see the [Jess Function List](http://herzberg.ca.sandia.gov/jess/docs/70/function_index.html) of the Jess language reference.

### Writing Jess Functions

The process of writing Jess functions is explained in detail in [Chapter 4, "Defining Functions in Jess"](http://herzberg.ca.sandia.gov/jess/docs/70/deffunctions.html) of the official Jess manual. In this section, we'll cover writing Jess functions that interface with the unique features of CTAT cognitive tutors. This section presumes you're familiar with Jess syntax and simple Jess functions.

#### Writing a matcher function

A matcher function is a function that compares observed student input to a predicted value in a unique way. As described in [section\_title](#input_matching), CTAT provides a number of basic matcher functions for use in Jess rules. If none of the existing functions perform matching in the desired way, you may want to write a new matcher function.

A matcher function in CTAT has a few characteristics. First, it should return a boolean value (true or false). This is so the `(predict)` function, which calls it, can itself return a boolean value. Second, the matcher function should consider both the predicted input (specified in the predict function) and student's input, both of which are provided as arguments to the matcher function. The example function below illustrates both of these characteristics:

    (deffunction equal-with-precision (?predictedInput ?studentInput)
      (< (abs (- ?predictedInput ?studentInput)) 0.02)
    )
    ...
    (predict newTextField DONT-CARE 2 equal-with-precision)

In this function, `equal-with-precision`, the student's input is first subtracted from the predicted input. If the absolute value of the resulting number is less than .02, the function returns true; otherwise, it returns false. The predict function is then used to see if the rule's predicted value ("2") is equal (within .02) to the student's value.

> **Note**
>
> To reference the matcher function, the function must be defined in either the [wmeTypes.clp](#jess_templates_file) file or production rules file before the matcher is called.

#### Evaluating the result of a function in a production rule

To evaluate the result of a function in a production rule, use the Jess function `eval`:

    (deffunction sum (?a ?b)
      (+ ?a ?b)
    )
    ...
    (predict-observable-action ?cell-name "UpdateTable" (eval sum 2 3) )

In this example, the result of adding '2' and '3' is passed as an argument to the `(predict-observable-action)` function. When the rule containing this call to `(predict)` is activated, CTAT determines if the selection (the value of ?cell-name), action ('UpdateTable'), and input ('5', the sum of '2' and '3') match the student's selection, action, and input exactly.

\_\_FORMULAS\_\_FD4YXIJT
Logging Student-Tutor Interactions
==================================

\[TBS\]

Mass Producing Example-tracing Tutors
=====================================

Using mass production, you can save time by authoring a large set of Example-tracing tutor problems in a spreadsheet. Based on a behavior graph template (a behavior graph with variables instead of problem-specific values), CTAT can then generate a behavior graph for each problem defined in the spreadsheet.

Below is an image depicting the mass production workflow:

![The mass production workflow](images/massprodworkflow-sm.png)

In this workflow, you will:

Enter variables to create a behavior graph (BRD) template in the Behavior Recorder.

Generate a problems table from CTAT that is based on the variables in the template.

Input problems into the problems table via a spreadsheet or plain-text editor.

Merge the problems table and behavior graph template to generate mass-produced behavior graphs.

Test and revise the behavior graph template, problems table, or both.

Enter variables to create a behavior graph (BRD) template
---------------------------------------------------------

In this phase of mass production, you can either create a new behavior graph through demonstration, or modify an existing one. But instead of authoring the content of hint and error messages, skills, and correct and incorrect student input, you will enter variables for these values.

> **Note**
>
> The following steps describe authoring a new behavior graph template from scratch. To modify an existing behavior graph, see [procedure\_title](#massprod-modify_existing_graph) below.

In CTAT, open the student interface for which you'd like to create multiple problems.

Select Set Start State as the author mode. If there are values in the initial state of your tutor that vary by problem, enter variable names in the interface instead of problem-specific valuesâ€”these will be entered into the spreadsheet laterâ€”using the following syntax:

`%(variableName)%`

This special syntaxâ€”percent sign, opening parenthesis, variable name, closing parenthesis, percent signâ€”is required to define variables; you will use it again when authoring hints and feedback.

> **Tip**
>
> Use descriptive variable names: they will be useful in the next phase when you enter your problem data into a spreadsheet.

When your start state is complete, select Graph &gt; Create Start State.

Author the behavior graph through demonstration, entering variables instead of correct text.

> **Tip**
>
> When demonstrating, focus on making a behavior graph that can apply to multiple similar problems.

> **Tip**
>
> For actions that don't allow the entering of a variable into the interfaceâ€”selecting a combo box item, for exampleâ€”interact with the widget to create a link in the behavior graph to act as a placeholder; then click that link and select Edit Student Input Matching. In the input field, enter variables as desired.

Annotate the graph with hint, error, and success messages, and skills, using variable names where desired.

If there are values in the initial state of your tutor that vary by problem, modify the start state of the problem to use variables.

Edit links in the graph using the Edit Student Input Matching dialog. In the selection, action, or input fields, enter variables as desired.

Edit hint, error, and success messages, and skills, using variable names where desired.

Generate a problems table based on the variables in the template
----------------------------------------------------------------

In this phase, you will generate a problems tableâ€”a tab-delimited spreadsheet for authoring multiple similar problems.

Select Tools &gt; Mass Production &gt; Create Problems Table.

In the Create Problems Table dialog, the current graph name is populated in the field. If you'd like to select a different BRD template, browse for and select the BRD template.

Click Create.

Select a location to save the problems table file and name the file without an extension (the .TXT extension will be added automatically).

Your problems table should now exist in the directory you specified above. If you receive an error, you may need to examine your behavior graph for typos (e.g., a variable name that starts with `%(` but does not end in `)%` ) and re-create the problems table.

Input problems into the problems table
--------------------------------------

You can now author your problems by inputting data into the problems table file. While the file is tab-delimited, and can therefore be edited with a text editor, we recommend that you use a spreadsheet program to enter problem data.

In a spreadsheet editor, your table should look similar to the one depicted in [figure\_title](#problems_table). In the spreadsheet, the first column lists the variables from your behavior graph template, while each column after the first represents a problem.

> **Important**
>
> Name your problems in the first row of the problems table; each BRD that is generated will use the first cell of its column for the behavior graph name.

![A sample problems table with problem names defined in the first row and variable values in all other rows.](images/mass_prod-excel.png)

When you are done inputing problem data, save your problems table.

> **Important**
>
> If using Microsoft Excel to edit your problems table, you may see a dialog stating that your file "may contain features that are not compatible with Text (tab delimited). Do you want to keep the workbook in this format?" Choose Yes to preserve the plain text format.

Merge the problems table and behavior graph template to generate mass-produced behavior graphs
----------------------------------------------------------------------------------------------

In this phase, you will generate behavior graph files from the behavior graph template and problems table. In Microsoft Office, a similar step is called "mail merge". Like mail merge, this step takes the problem data you inputted and substitutes it for variables throughout the template.

In CTAT, select Tools &gt; Mass Production &gt; Merge Problems.

In the first field, browse for and select the behavior graph template file.

In the second field, browse for and select the problems table.

Click Merge. You will be prompted to browse for and select a folder to store the mass-produced behavior graphs.

Select a folder to store your mass-produced behavior graphs.

> **Tip**
>
> Blank cells in the problems table can cause the merge process to fail. For blank values, use the text `NA`.

Test and Revise
---------------

With the student interface open and CTAT in Test Tutor mode, test the mass-produced behavior graphs by opening them individually and attempting to solve the particular problem.

Revise the problems table and/or behavior graph template, if necessary. If you need to change the variables or structure of the behavior graph, edit the behavior graph template in the behavior recorder as described in [procedure\_title](#massprod-modify_existing_graph). If you make changes to the graph template (ie, if you remove or add mass production variables), you will need to modify the problems table and re-merge.

> **Caution**
>
> Be careful not to overwrite your existing problems table. If you have filled in your problems table, overwriting it via the Create Problems Table command will erase your work. To get around this issue, add or remove variables in the problems table to reflect the variables present in the graph template. If you're uncertain which variables are present, generate a new problems table with a different name and compare it to the original.

Author  
The person creating the tutor.

Behavior Recorder  
The CTAT tool that enables recording of a problem-solving demonstration. The Behavior Recorder creates and maintains the behavior graph, and allows you to edit it.

Cognitive Tutor  
A computer tutor that works by following the student in a process called model tracing. In model tracing, the tutoring system maintains a model of problem solving that is 'traced' (compared) against the student's actions. This cognitive model is commonly applicable to various problems in the same domain. The author creates a cognitive model by writing production rules that characterize the variety of strategies and misconceptions students may acquire. (Cognitive Tutors are sometimes are also called "Production Rule Tutors", a reference to the production rules you create.) Feedback during problem solving is given based on current state of the model (also called working memory) and the rules that represent student cognition and action.

Example-tracing Tutor  
A computer tutor that works by comparing student actions with the steps encoded in a behavior graph (BRD file). The author creates this graph by demonstrating problem-solving steps with the student interface. Each problem requires a separate behavior graph; however, you can generate multiple isomorphic (or similar) problems more easily using CTAT's mass production feature. Feedback during problem solving is given based on the student's current state in the graph and the possible next actions (or links) represented in the graph.

Start State  
The initial state of a problem, entered into the behavior graph before any problem-solving behavior has been demonstrated. Generally, you should enter into the student interface information required for the student to solve the problem before creating (storing) the start state.

Student interface  
A graphical user interface (GUI) of a tutor with which a student interacts. When opened with CTAT, it can be used to author problem-solving steps by demonstration. CTAT supports both Java, HTML, and Flash student interfaces, although other technologies could be used. The student interface is built by using an interface builder such as Window Builder in the Eclipse IDE (for Java interfaces), the Flash IDE (for Flash student interfaces), or an HTML editor (for HTML interfaces).

Widget  
An interactive component of the student interface of a tutor. A student commonly manipulates a widget during problem solving. JCommMultipleChoice, JCommButton, and JCommTextField are all examples of Java CTAT widgets; CommJumble, CommTextArea, and CommCheckBox are examples of Flash CTAT widgets (also refered to as "components"); CTATComboBox, CTATNumberLine, and CTATSubmitButton are examples of HTML CTAT widgets.