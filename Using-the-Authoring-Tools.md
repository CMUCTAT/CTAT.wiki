Using the Authoring Tools
=========================

This section .

Getting Started with CTAT
-------------------------

To create a new tutor, or to work with an existing tutor, start by opening CTAT. You can try using one of the example student interfaces installed with CTAT as a starting point to familiarize yourself with the tools.

1.  To work with an HTML tutor or a Flash tutor:
    -   Open CTAT for HTML and Flash.
2.  Open the student interface:
    -   To open an HTML student interface from CTAT, select **File > Launch HTML Interface**, and select the **.html** file representing the student interface.
    -   To open an HTML student interface from the CTAT HTML Editor, select **View > Launch Interface**, and select the **.ed.html** file representing the student interface.
    -   To open a Flash student interface, either open the Flash source file (.FLA) in the Flash IDE and test the Flash movie or open the Flash movie (.SWF) in the Flash Player directly.
3.  With the student interface connected to a new Graph window, enter a start state in the student interface for the problem to be solved. For example, in the Fraction Addition student interface, you might enter the values for the two given fractions. When you are done, select **Graph > Create Start State**. When prompted, enter a name for the start state node to create the top-level node for your graph.
4.  For an Example-tracing tutor, you should demonstrate the solution steps for the problem. See [[Example-tracing Tutors]] for more information on building an Example-tracing tutor.

    For a Cognitive Tutor, you will examine working memory, modifying it if necessary, and write production rules. See [[Cognitive Tutors (Jess)|Cognitive-Tutors-Jess]] for more information on building a Cognitive Tutor.

> **Note:** If you are new to building tutors with CTAT, you may want to explore the example-based [[tutorial|Creating-an-example-tracing-tutor]].

To create a new student interface for your tutor, you will work in either an HTML editor or the Flash IDE. When you would like to add behavior to the tutor, you will launch both the student interface and the CTAT program as described above.

Working with Behavior Graph (BRD) Files
---------------------------------------

A problem for a student to solve is described in a behavior recorder data file, or BRD file. It describes the initial state of the problem (also known as the "start state" or the problem statement) that defines the problem; the initial state is stored in the top-level node of the graph. The BRD file also describes the steps students should take (or shouldn't take) as links in a node-link graph. Links in the graph represent actions that can be taken by the student or the tutor (in the case of a tutor-performed action). Nodes in the graph represent stopping points between actions; they store no information about problem-solving. In addition, the BRD file describes the graph properties that control behavior such as whether or not to show hints and other feedback to the student.

[Link Types](#link-types) describes the different link types represented in a behavior graph. [Navigating a BRD](#navigating-a-behavior-graph-brd-in-the-behavior-recorder) explains how to navigate a behavior graph.

### Behavior Graph Options

CTAT provides a number of options that affect Example-tracing tutor behavior for a single behavior graph (BRD) file. For a given graph, each option is either true (checked) or false (unchecked).

1. Click the **Graph** menu from the menu bar.
2. Toggle one of the graph options by selecting it from the bottom of the menu.

You can also specify the order in which the steps in the graph can be performed; steps can be "Ordered" or "Unordered". By default, steps are "Ordered". That is, the student must perform the steps in the order you demonstrated them in the graph. Ordering of steps is controlled in the **Group Editor** window.

**To change the order to "Unordered" for the entire graph:**
- Right-click (Windows) or **Control+Click** on "Top Level" in the **Group Editor** window. When you create a new behavior graph, all steps are considered part of the "Top Level" group by default.
- Select **Ordered** from the pop-up menu to disable it.

> **Note**
>
> The group editor allows you to create multiple groups of steps that are either ordered or unordered, and groups can be "nested" withing other groups. Groups are covered in more detail in [[Example-Tracing-Tutors]].

These settings are stored as properties of the graph in the BRD file, and therefore affect the current graph only. The available behavior graph options are described in [[CTAT Preferences|ctat-basics#new-graphs]]. 

### Link Types

A link can represent one of four different action types: "correct", "incorrect", "suboptimal", and "incorrect, but not modeled". These terms are defined below.

**Correct Action**  
A preferred, correct action. This type of link is traversed when matched with a student's action. A correct action link can have feedback associated with it that is displayed to the student when the link is matched; it can also have a variable number of hints that are displayed sequentially when the student requests a hint. Visual feedback to the student is commonly a green outline or green text on the component specified as the selection of the correct action.

**Incorrect Action (Bug)**  
An incorrect action. This type of link is not traversed when matched. As one cannot progress _through_ an incorrect action link, it is not possible to have links beyond an incorrect action link. This type of link can have a variable number of _bug_ messages that are displayed to the student when they perform the incorrect action specified on the link. Visual feedback to the student is commonly a red outline or red text on the component specified as the selection of the incorrect action.

**Suboptimal Action (Fireable Bug)**  
A correct action that is suboptimal. Unlike the incorrect action link, a suboptimal action link _is_ traversed when performed; a student can travel down a "suboptimal path". This type of link can have a variable number of "bug" messages that are displayed to the student when they perform the action specified on the link. Visual feedback to the student is commonly a red outline or red text on the component specified as the selection of the suboptimal action.

**Incorrect Action not in Model (Untraceable Error)**  
An incorrect action that is not modeled by the cognitive model. This type of link is used to identify errors that should not be traced by Jess, the rule engine used in **Cognitive Tutor (Jess)** mode, when running an automated test with the graph (i.e., **Test Cognitive Model on All Steps**).

### Navigating a Behavior Graph (BRD) in the Behavior Recorder

As you create links and nodes in the graph, you may want to jump to a particular state in a problem, or walk through a path of problem-solving steps. As you do so, the student interface will update to show the current state.

**To jump to a state in the problem:**
- Click the node in the graph corresponding to the desired state. If you're not sure which node corresponds to a state, click it and view the student interface. The student interface updates to reflect the current state.

  > **Tip**
  >
  > You can rename nodes in the graph with descriptive titles so that they better describe the problem's state. To rename a node, **Right-click** (Windows) or **Control+Click** (Mac) the node and select Rename. Then enter a new name for the node.

**To jump to the start state of the problem:**
- Press **Control+1** with the Graph window as the currently focused window, or select **Graph > Jump to Start State** from the menu.

**To walk through a sequence of preferred steps:**
1. Click the node in the behavior graph representing the starting state from which you'd like to start the sequence.
2. Press **Alt+Down Arrow** to walk forward on the preferred path. The currently selected node in the graph updates with each step, as does the student interface.

**To undo a step or sequence of steps:**
- Press **Alt+Left Arrow** with the Graph window as the currently focused window, or select **Graph > Retract Last Step**. The Behavior Recorder retracts the last step and updates the student interface.

### Behavior Graph Editing

Rewiring
: change the structure of a graph by dragging and dropping the end of a link to point to another node.