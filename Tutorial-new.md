Building an example-tracing tutor for fraction addition
=======================================================

Last updated July 11, 2016

Table of Contents
-----------------

1. [Introduction](#introduction)
2. [Run the student interface and CTAT](#run-the-student-interface-and-ctat)
3. [Create a start state](#create-a-start-state)
4. [Demonstrate Solutions](#demonstrate-solutions)
5. [Annotate solution steps](#annotate-solution-steps)
    1. [Incorrect steps](#incorrect-steps)
    2. [Hint messages](#hint-messages)
    3. [Skill labels](#skill-labels)
    4. [Save your changes](#save-your-changes)
6. [Test your tutor](#test-your-tutor)
7. [Optional: Convert your tutor into a quiz](#optional-convert-your-tutor-into-a-quiz)

### Prerequisites:

-   CTAT 4.2+
-   **For HTML version of fraction addition:**
    -   Student interface: The HTML code for an example interface is available for download [here](https://github.com/CMUCTAT/CTAT/blob/master/Examples/FractionAddition.html).
    -   Click on the **Raw** button, then save the browser page to a package folder in your CTAT Workspace (e.g., `<ctatworkspace>\FractionAddition\HTML\FractionAddition.html`).

> **Note:** 
> 
> If you have built your own Fraction Addition interface by following the steps in [Building a student interface for fraction addition]() you can use your own interface.

Introduction
------------

In this tutorial, you will use a completed student interface and CTAT's Behavior Recorder to author an Example-tracing Tutor for the fraction addition problem 1/4 + 1/6. You will author the tutor by demonstration, without programming. As an optional step, you can convert your tutor into a quiz, in case you want to just assess student knowledge and not to also teach the student in the domain of instruction: in a quiz, the tutor's feedback to the student is suppressed.

An Example-tracing Tutor is primarily composed of a student interface and a Behavior Recorder graph (BRD file) that stores data on the current problem. Multiple BRDs (problems) are often used with a single student interface.

When authoring an Example-tracing Tutor, both the student interface and CTAT must be running, as they communicate with one another during the authoring process.

Run the student interface and CTAT
----------------------------------

The first step in authoring an Example-tracing tutor is to open both the student interface and CTAT. 

### To open an HTML student interface for fraction addition:

1.  Launch **CTAT for HTML and Flash**.
2.  Select **File &gt; Launch HTML Interface**. Locate and open the fraction addition interface HTML file; the interface will open in your browser.
3.  Position CTAT and the HTML fraction addition interface so that both windows are visible.

> ![](http://ctat.pact.cs.cmu.edu/images/alert_32.gif) You must open the HTML student interface using the **Launch HTML Interface** menu option in the tools. This will enable the HTML student interface to communicate with CTAT.

![Launching both the HTML student interface and CTAT](http://ctat.pact.cs.cmu.edu/images/fraction_addition_authoring_html.png)

_Figure: Positioning the HTML student interface for fraction addition and 'CTAT for HTML and Flash' side-by-side._


Create a start state
--------------------

Once your interface is running and connected to CTAT, the next step is to create the initial problem state, or "start state". In your student interface, enter the two fractions 1/4 and 1/6 in the Given Fractions column.

To make this state the start state for the given problem, select **Graph &gt; Create Start State** from the menu in CTAT. When prompted for a start state name, enter **1-4+1-6**, and click OK. You should now see your start state in the Graph window as a new node titled "1-4+1-6".

![Graph start state](http://ctat.pact.cs.cmu.edu/images/wiki/start-state.png)

Demonstrate Solutions
---------------------

After creating a start state, demonstrate correct and alternate answers, as well as common errors, that students might make for this problem. CTAT's behavior recorder will record the demonstrated behavior in the form of a "behavior graph".

Ensure that CTAT's **Author Mode** is set to **Demonstrate** (see below). Then demonstrate a correct solution to the problem. The behavior recorder records each demonstrated step as a 'link'—the line connecting two nodes—in its graph. In the graph, actions are represented by links, while states are represented by nodes.

![](http://ctat.pact.cs.cmu.edu/images/wiki/ctat-author_mode-demonstrate.png)

_Figure: Author Mode is set to Demonstrate._

![](http://ctat.pact.cs.cmu.edu/images/wiki/one-path.png)

_Figure: One solution path demonstrated._

You can demonstrate an alternative solution path—one which is correct but not preferred—by clicking on the start state node in the behavior graph, and demonstrating the solution steps for that path. For 1/4 +1/6, you might demonstrate a solution where the student multiplies the denominators to get a common denominator of 24. This solution is valid, but not preferred, as '24' is not the least common denominator. Preferred paths in the graph show thick lines for edges, while unpreferred paths show a thin line.

![](http://ctat.pact.cs.cmu.edu/images/wiki/two-paths.png)

_Figure: An alternate solution path demonstrated._

If you forget to include a solution step, click on the node that precedes that step (you'll see the student interface update to reflect the state of that node), then demonstrate your step.

> **Tip:** 
>
>It is good practice to include a "Done" action at the end of each path in your behavior graph for two reasons: first, it is part of a cognitive skill to know when a problem is solved; second, when you create a curriculum consisting of a series of problems, the "Done" action, when accepted by the tutor, is a signal to present the next problem.

To demonstrate a "Done" action, click on the last state of a solution path in the graph to make it the current state. Then click the "Done" button in the student interface.

![](http://ctat.pact.cs.cmu.edu/images/wiki/demonstrate-done-step.png)

_Figure: "Done" step demonstrated at the end of a solution path._

Annotate solution steps
-----------------------

### Incorrect steps

Now you will demonstrate an incorrect step in the problem, so that the tutor will be able to recognize this error when it is performed by students. In general, any student input that is not recognized by the tutor is marked as incorrect; but by defining incorrect steps in the graph, the tutor will be able to provide a customized error feedback message for the specified input.

For the current simple problem, we will focus on the error (presumed to be common by students who have not yet mastered fraction addition) of adding the two denominators of dissimilar fractions without converting them. For the current problem, they would enter `10` as either of the converted denominators, or the answer denominator, rather than a common denominator such as `12` or `24`.

In the graph, first click on the start state; this will reset the interface to the start state. Next, type `10` in either of the fields for the denominator of the converted fraction. You should see a new link and state appear in the Behavior Graph.

By default, the behavior recorder assumes that any demonstrated solution step represents a correct step. When demonstrating incorrect actions, you therefore need to mark them explicitly as incorrect behavior. So right-click the label on the link that was created for an input of `10` and select **Change Action Type &gt; Incorrect Action (Bug)**. 

![](http://ctat.pact.cs.cmu.edu/images/wiki/incorrect-action.png)

_Figure: Setting an incorrect action._

At the prompt to edit the error message, enter an error message that the student will see when they perform this action. 

![](http://ctat.pact.cs.cmu.edu/images/wiki/edit-bug-message.png)

_Figure: Setting a message for an incorrect action._

The label on the link changes from green to red to indicate that it is an incorrect step. Note that when a student performs an incorrect action, the student will not advance past the incorrect link; the parent state (in this case, the state "1-4+1-6") remains the current state, allowing the student to enter correct input.

![](http://ctat.pact.cs.cmu.edu/images/wiki/incorrect-link-label.png)

_Figure: Incorrect link._

You can repeat this process for any incorrect action. 

### Hint messages

You can attach hints to the links that represent correct actions. These hints will be displayed when the student requests a hint. Typically, multiple levels of hints are available for each action. 

To define a hint message, click on a green action label displayed on an edge. From the pop-up context menu, select **Edit Hint and Success Messages**. Here you can define hints that will be shown to the student when they request a hint by clicking on the Hint button. 

![](http://ctat.pact.cs.cmu.edu/images/br-edit_hints.png)

_Figure: Editing hints for a link_

> **Note:** 
>
> You can not "demonstrate" a hint by clicking on the Hint button. 

### Skill labels

In this step you will add skill names (also known as production rule names or knowledge component labels) to the links in the behavior graph. The skill names correspond to the skills the student needs to perform in order to complete the problem. Later, if you create production rules for your tutor, you will create production rules that correspond to each skill name. When creating an Example-Tracing tutor, you do not need production rules, but the skill names will also be used for knowledge tracing.

To view and edit skills, you need to turn on the skill name display. This allows you to view the skill labels for each link. To do so, select **View &gt; Show Skill Labels** from the CTAT menu. You should see some labels with "unnamed" appear on the graph. These labels are the skill names.

To edit a skill name for a step, right-click the skill name label for that link and select **Edit Skill Name**. A dialog box titled "Edit skill name 'unnamed'" will appear.

![](http://ctat.pact.cs.cmu.edu/images/edit_skill_name.png)

_Figure: The skill context menu_

In the **Edit Skill Name** dialog, enter a name for your skill and skill set. The "Skill set" field refers to the category of the skill, such as "fraction-addition". If your interface includes a CTAT Skill Window, you can also enter a label that will be displayed to the student; otherwise the skill name will be displayed.

![](http://ctat.pact.cs.cmu.edu/images/wiki/edit-skill-name-dialog.png)

_Figure: Setting a skill name, set name, and label for the skill window._

Subsequent skill name dialogs will allow you to choose from a list of existing skills that you have defined. 

### Save your changes

Select **File &gt; Save Graph** (or use the keyboard shortcut Ctrl-S or Cmd-S) to save the behavior graph to a directory in your CTAT Workspace (e.g., `<ctatworkspace>\FractionAddition\FinalBRDs\`).

Test your tutor
---------------

You can now test the tutor you have created. Set CTAT's Author Mode to **Test Tutor**.

![](http://ctat.pact.cs.cmu.edu/images/wiki/ctat-author-mode-test.png)

_Figure: Setting Author Mode to Test Tutor._

To test your tutor from the beginning, click the start state in the behavior graph; then interact with the student interface.

To test from any other step in the problem, click the desired state in the behavior graph—the student interface will update to reflect the problem-solving state—and then interact with the student interface.

You can switch between Demonstrate and Test Tutor modes while authoring to iteratively test and refine your tutor.

Optional: Convert your tutor into a quiz
----------------------------------------

The tutor you have created provides feedback to teach the student how to solve the problem. The interface components will turn green or red, respectively, as the student enters correct or incorrect answers; the error messages seek to dispel common misconceptions; and the hints tell the student what to do next. Sometimes, however, your purpose may be not to teach but to simply assess the student's knowledge: you want to test what the student can do without hints or feedback.

CTAT permits you to convert a tutor into a quiz by making the feedback invisible to the student. In a quiz, the system still determines (and logs) whether each student answer is right or wrong, and it still recalculates skill levels internally, but it suppresses all correct/incorrect indications, error messages and hints from the student interface.

To create a quiz from a CTAT tutor, select **Graph &gt; Feedback Policy** from the CTAT menu bar. There are 5 feedback choices:

1.  **Show All Feedback**: ordinary tutoring behavior, with all hints and feedback.
2.  **Delay Feedback**: no feedback until the student clicks the Done button. Then, if enough student answers are right to form a path of correct links to the Done step in the behavior graph, the system considers the problem complete and will advance to the next problem. If not, the right/wrong (green/red) feedback is made visible on all attempted selections and the hint window shows the message, "You are not done yet"; the student must correct the errors to complete the problem.
3.  **Hide All Feedback**: ordinary quiz behavior, with internal grading and logging but no feedback to the student. The student can advance to the next problem by clicking the Done button at any point, even if steps are undone.
4.  **Hide feedback but require all steps**: like Hide All Feedback, but the student cannot advance to the next problem until all required steps on a path from the start state to the Done step have been attempted. That is, the Done button will return buggy feedback if any required step is left blank.
5.  **Hide feedback but enforce constraints**: like Hide All Feedback, but ordering and link traversal minimums and maximums are enforced.

![](http://ctat.pact.cs.cmu.edu/images/wiki/ctat-feedback-policy.png)

_Figure: Choosing a feedback policy to convert a tutor into a quiz._

