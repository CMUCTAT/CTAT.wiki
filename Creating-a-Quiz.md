# Creating a Quiz

Tutors provide feedback to teach the student how to solve the problem. The interface components will turn green or red, respectively, as the student enters correct or incorrect answers; the error messages seek to dispel common misconceptions; and the hints tell the student what to do next. Sometimes, however, your purpose may be not to teach but to simply assess the student's knowledge: you want to test what the student can do without hints or feedback.

CTAT can be used to create quizzes as well as tutors. In fact, almost any example-tracing tutor can be used as a quiz,  pre-test, or post-test by simply changing the feedback policy set in a tutor's graph to one that suppresses feedback. 

## Create a new quiz

To create a quiz from scratch, you will need to create a new HTML interface and a new graph. The process is essentially the same as creating a tutor in CTAT with some minor differences. If you haven't created a tutor before, you might want to work through [[Creating an example-tracing tutor]] first.

### Create a new HTML interface
You create an interface for a quiz the same way you create a tutor interface. You can use the [[CTAT HTML Editor]] to build your interface (or you can create it by hand using CTAT HTML components). Some interface components, however, are less useful in a quiz. 

* A [[CTATDoneButton]] is _required_ in the interface.
* A [[CTATHintButton]] is not required; if one is included, it will be hidden from the student.
* A [[CTATHintWindow]] is optional. 
* A [[CTATSkillWindow]] is optional and not recommended; if one is included and the graph defines skills, it might provide clues to the student.

### Create a new behavior graph

As with tutors, you create a graph for a quiz by entering the start state (if any) in the interface, creating a start state node in a new Graph window, and demonstrating correct input. There is no need to demonstrate incorrect steps or  alternate paths, or to define hint messages. 

* Graphs for quizzes typically contain a single path ending in a Done step.
* Select a feedback policy to prevent feedback from being given to the student. The feedback policy can be set for a graph from the **Graph > Feedback Policy** menu in the authoring tools. (See [Choose a feedback policy](#choose-a-feedback-policy).)

## Choose a feedback policy

CTAT supports several feedback policies. The policy set by default for all new graphs is **Show All Feedback**. There are two feedback policies that are most commonly used for quizzes and tests:
- **Hide All Feedback**: Behavior graphs that have this policy set display no feedback to the student. Hiding feedback includes the following: 
    * Bug messages and success messages are not displayed.
    * If the interface includes a CTATHintButton, the hint button is hidden so that the student cannot request hints. 
    * Interface components do not turn green or red based on the student's input. 
    * Students can enter input in any order, and they can change their answers as many times as they like; only the final answer is submitted as the student's input when the Done button is clicked.
    * If using the **Hide All Feedback** policy, you might want to prompt the student to confirm that they are done before their answers are submitted. This prompt can be enabled from the **Graph > Confirm Done** menu.

    ![](http://ctat.pact.cs.cmu.edu/images/wiki/quiz-confirm-done.png)

    _Figure: Prompt the student to confirm that they are done._

- **Hide feedback but require all steps**: In addition to the behavior for **Hide All Feedback**, this policy also requires that the student provide an answer to every question before submitting. If the student presses the Done button but has not answered every question, a message is displayed in the Hint window informing the student that they must enter a value for every question. (If the HTML interface does not include a Hint window, this message is displayed in a popup window.)

A third policy, **Hide feedback but enforce constraints**, is also available. No feedback will be displayed, but ordering of steps and the number of attempts at steps (link traversal minimums and maximums) are enforced.

## Convert a tutor into a quiz

CTAT permits you to convert a tutor into a quiz by making the feedback invisible to the student. In a quiz, the system still determines (and logs) whether each student answer is right or wrong, and it still recalculates skill levels internally, but it suppresses all correct/incorrect indications, error messages and hints from the student interface.

To create a quiz from a CTAT tutor, select **Graph &gt; Feedback Policy** from the CTAT menu bar. 

![](http://ctat.pact.cs.cmu.edu/images/wiki/ctat-feedback-policy.png)

_Figure: Choosing a feedback policy to convert a tutor into a quiz._



