[![](images/ctaticon16.png)](http://ctat.pact.cs.cmu.edu "CTAT Home") [Cognitive Tutor Authoring Tools 4.0](index.html) &gt; [Using the Tools](using_the_tools.html) &gt; [Example-tracing Tutors](using_CTAT-example-tracing.html) &gt; **Generalize**

### <span id="generalize"></span>3.2. Generalize

<span class="section">[3.2.1. Input Matching](generalize.html#input_matching)</span>
<span class="section">[3.2.2. Student- and Tutor-Performed Actions](generalize.html#tool-performed_actions)</span>
<span class="section">[3.2.3. Ordering Constraints](generalize.html#link_groups_and_ordering_constraints)</span>
<span class="section">[3.2.4. Optional Steps and Minimum/Maximum Traversals](generalize.html#optional_steps)</span>

You can generalize a complete graph to account for various problem-solving strategies, as well as a varieties of student input and step order. By generalizing, you're adding flexibility to a single graph structure to allow for a greater variety of student behavior.

Generalizing a behavior graph enables you to:

-   Specify a range or set of student input values to match on a given step;

-   Enable the tutor to perform some steps;

-   Constrain the order in which steps should be performed by the student.

#### <span id="input_matching"></span>3.2.1. Input Matching

In an Example-tracing Tutor, each action that a student performs is compared by the tutor against the set of potential actions described in the graph. Specifically, the tutor compares the student's 'selection' (widget), 'action' (interaction type), and 'input' (entered value) with those on the links of the graph. Whether this comparison is against all links in the graph or a specific subset of links depends on the graph's ordering constraints (see <a href="generalize.html#link_groups_and_ordering_constraints" class="xref" title="3.2.3. Ordering Constraints">Section 3.2.3, “Ordering Constraints”</a>).

You commonly edit student-input matching to match a wider range of student input (i.e, beyond the input you demonstrated), but you can also generalize matching on widget selection and action.

**To edit student-input matching:**

-   Double-click a link's label in the graph.

<span id="N10434"></span>
**Figure 2.1. Edit Student Input Matching dialog**

![Edit Student Input Matching dialog](images/edit_student_input_matching.png)

When CTAT compares a student action with that defined on a link, it can do so precisely (an exact match), or by another method (eg, a regular expression, range, wildcard, or any value). The type of comparison is specified on each link in the graph. By default, the type of comparison is an 'exact' match. Other types of input matching can be specified for a link:

Exact Match  
The default matching type. Requires that the student's selection, action, and input match exactly with that specified on the link.

Any Match  
Any input value for the specified selection and action is considered a match.

Range Match  
A value within the specified numeric range is considered a match. Includes the minimum and maximum values (eg, 0-100 would match inputs of 0, 2, 10.12, or 100).

Wildcard Match  
A value that matches the wildcard pattern is considered a match. A wildcard \* denotes any number of characters. Special characters such as {, \\, or & should be avoided—for these, use a regular expression match. A wildcard expression can be used for selection, action, and/or input.

Example 1: "\*\_text" would match "\_text", "this\_text", or "123abc\_text".

Example 2: "abc\*xyz" would match "abcxyz", or "abc123xyz".

Regular Expression Match  
A value that matches the regular expression is considered a match. Uses the Java regular expression engine. A regular expression can be used for selection, action, and/or input. Regular expression matching is the most powerful type of matching in CTAT.

Below are six examples that illustrate some of the regular expression conventions. For a complete reference and tutorial, see <a href="http://java.sun.com/docs/books/tutorial/essential/regex/" class="link">Sun's Java Regular Expression Lesson</a>.

Example 1: The regular expression `^cat$` would match 'cat', but not 'a cat', 'cat one', or 'Cat'; the '^' character specifies beginning of a line, and '$' specifies end of a line.

Example 2: The regular expression `animal.` would match 'animals' or animale', but not 'animal' or 'animales'; the '.' character represents any single character.

Example 3: The regular expression `[THK]im` would match 'Tim', 'Him', or 'Kim', but not 'Jim'; any single character from the set of characters between the square brackets can be used in the match.

Example 4: The regular expression `a{3}` would match 'aaa' or 'aaaaaa' (it would match this twice), but not 'aa'; the number between the braces specifies the number of times the preceding character must occur to match.

Example 5: The regular expression `.*hello` would match 'hi hello', 'xhello', or 'hello'; the '\*' character represents zero or more occurrences of the preceding character, and '.' represents any character.

Example 6: The regular expression `\d\w\W` would match '0z!' or '09@', but not 'b1+' or '4!!'; \\d represents a digit (0-9), \\w represents a word character (a-zA-Z\_0-9), and \\W represents a non-word character.

Formula Match  
An expression that calculate a value (or set of values) used to test against the student's input. (see <a href="formulas.html" class="xref" title="5. Generalizing an example-tracing tutor with formulas">Section 5, “Generalizing an example-tracing tutor with formulas”</a>)

#### <span id="tool-performed_actions"></span>3.2.2. Student- and Tutor-Performed Actions

Steps in a behavior graph can be either <span class="emphasis">*student-performed*</span> (steps the student should perform) or <span class="emphasis">*tutor-performed*</span> (steps that the tutor itself should perform). While a student-performed step specifies behavior the student should perform while using the tutor, a tutor-performed step specifies an action that the tutor software will perform on the interface. Tutor-performed steps are therefore powerful links that can be used to complete problem-solving steps, make changes to the student interface such as hiding or showing a widget, or perform other actions that you specify.

By default, demonstrated steps are stored in the behavior graph as correct steps that a student should perform when using the tutor. Steps such as these have an <span class="emphasis">*actor*</span> of student; that is, they are performed by the student. For steps where the tutor performs the step, the actor is the tutor itself—a tutor-performed action.

<span id="N1049F"></span>
**To specify a tutor-performed action:**

1.  <span class="emphasis">*Create a new link*</span> (optional) - while in Demonstrate mode, demonstrate a step in the student interface. For steps that cannot be demonstrated (e.g., hiding an interface widget), create a blank step in the graph by right-clicking a node in the graph and choosing <span class="guimenuitem">Add Blank Step</span>.

2.  <span class="mousebutton">Right-click</span> (Windows) or <span class="keycap">**Control**</span>+<span class="mousebutton">Click</span> (Mac) on the action label of the link in the graph for which you'd like to specify a tutor-performed action.

3.  Select <span class="guimenuitem">Edit Student Input Matching</span>.

4.  To the right of <span class="guilabel">Actor</span>, select <span class="guilabel">Tutor</span> (see <a href="generalize.html#edit_sai-tutor" class="xref" title="Figure 2.2. Specifying a tutor-performed action">Figure 2.2, “Specifying a tutor-performed action”</a>).

<span id="edit_sai-tutor"></span>
**Figure 2.2. Specifying a tutor-performed action**

![Specifying a tutor-performed action](images/edit_sai-tutor.png)

![\[Note\]](images/note.gif)
Note
A tutor-performed action (TPA) can be evaluated or unevaluated. An evaluated TPA is performed by the tutor as if the student performed the step, while an unevaluated TPA means that the tutor will perform the step but will not evaluate the specified input or lock the widget. Use unevaluated TPAs for steps that cannot be demonstrated, such as hiding, locking and highlighting widgets, and for configuring the initial settings of a component (e.g., CTATNumberLine) at the beginning of a problem. Tutor-performed actions can only be specified for links where the matching type is <span class="guilabel">Exact Match</span>.

##### <span id="timing_tool-performed_actions"></span>Timing of tutor-performed actions

A tutor-performed action link in a graph is activated by the tutor whenever the state before the tutor-performed link becomes the current state. In an ordered group of links, this process is intuitive: when the state preceding the tutor-performed action link becomes the current state, the tutor-performed action link is then activated. Slightly less intuitive is that this criterion—that a state with a single outgoing tutor-performed action link becomes the current state—applies for unordered groups of links as well (see <a href="generalize.html#link_groups_and_ordering_constraints" class="xref" title="3.2.3. Ordering Constraints">Section 3.2.3, “Ordering Constraints”</a> below).

#### <span id="link_groups_and_ordering_constraints"></span>3.2.3. Ordering Constraints

In a tutorable activity, you may want to specify which problem-solving steps come before other steps. In what order (if any) should the correct steps be completed by the student?

You can specify ordering constraints in CTAT by grouping steps, and specifying whether each group of steps can be completed in any order or sequential order. In addition, you can nest groups of steps. Using these basic tools, you can construct complex step-ordering constraints in your tutor.

The most basic example of an ordering constraint is when all steps in a problem or activity make up a single group of steps and that group is either <a href="generalize.html#ordered_or_unordered_group" class="link" title="Ordered or Unordered"><span class="emphasis"><em>ordered</em></span> or <span class="emphasis"><em>unordered</em></span></a>. When you create a new behavior graph, all steps are considered part of this group by default.

**To view and edit ordering constraints**

-   Display both the <span class="guimenuitem">Group Editor</span> and <span class="guimenuitem">Group Creator</span> windows by selecting them each from the menu <span class="guimenu">Windows</span> <span class="guimenuitem">&gt; Show Window</span>.

<span id="N10509"></span>
**Figure 2.3. The Group Editor and Group Creator windows**

![The Group Editor and Group Creator windows](images/group_windows-highlighted.png)

**To create a group of steps (links):**

1.  Select links from the behavior graph by holding CTRL or SHIFT and clicking each of the links (the arrows). (Alternatively, you can click and drag to draw a bounding box around the desired links.)

2.  In the <span class="guimenuitem">Group Creator</span>, click <span class="guibutton">Create Group</span>. Enter a name for your group.

Traversal Count (optional)

**To add or remove links from a group:**

1.  In the <span class="guimenuitem">Group Editor</span>, select the group to modify.

2.  Select links in the behavior graph to add or remove.

3.  In the <span class="guimenuitem">Group Creator</span>, click <span class="guibutton">Add/Remove Links</span>.

In the <span class="guimenuitem">Group Editor</span>, you can also <span class="guimenuitem">rename</span> a group, <span class="guimenuitem">delete</span> a group, or choose whether its should be visualized in the behavior graph (<span class="guimenuitem">Displayed On Graph</span>).

![\[Note\]](images/note.gif)
Note
Deleting a group places its links in the group above it; it does not delete steps from the behavior graph.

##### <span id="ordered_or_unordered_group"></span>Ordered or Unordered

A group of steps is either ordered or unordered.

Ordered  
The student has to perform the entire series of steps in the order they appear in the graph, from the start state node toward the final "done" step, for the problem-solving behavior to be considered correct.

Unordered  
The student can perform the steps in any order for the behavior to be considered correct.

Ordered and unordered groups are visualized in the current behavior graph as rectangles and ovals, respectively.

<span id="N10565"></span>
**Figure 2.4. Behavior graph visualization of ordering constraints on groups of steps**

![Behavior graph visualization of ordering constraints on groups of steps](images/groups-boxes.png)

##### <span id="N1056D"></span>Reenterable

A group of steps is either "reenterable" or "not reenterable". "Reenterable" means that once the student starts working on a step in the group, the student may "leave" that group of steps to work on others, returning to it (reentering it) later. If a group is "not reenterable", the student <span class="emphasis">*must*</span> complete that group of steps once she starts it.

Another way of thinking about "not reenterable" is the phrase "you start, you finish": if you start working on this group of steps, you have to finish working on all if them before you can move on.

##### <span id="N10577"></span>Next steps

Experiment with ordering constraints in your tutor, modifying the ordered/unordered and "reenterable" settings for each group.

Try combining ordering constraints with <a href="generalize.html#optional_steps" class="link" title="3.2.4. Optional Steps and Minimum/Maximum Traversals">optional steps</a>, <a href="formulas.html" class="link" title="5. Generalizing an example-tracing tutor with formulas">formulas</a>, and/or other types of <a href="generalize.html#input_matching" class="link" title="3.2.1. Input Matching">student-input matching</a>.

#### <span id="optional_steps"></span>3.2.4. Optional Steps and Minimum/Maximum Traversals

You can set a mimum and/or maximum number of a times a step should be performed by a student. CTAT refers to these events as "traversals"―that is, a successful match, by the tutor, on a student's action.

By default, the minimum and maximum traversals for a step are both set to "1": the student should perform the step once, but not more than once. You can use this feature to designate a step as optional by setting its minimum required traversals to "0".

Minimum and maximum traversals can be set on any correct or suboptimal-action step in an example-tracing tutor.

**To set minimum and maximum traversals:**

1.  Click a link's action label in a behavior graph and select <span class="guimenuitem">Set min/max traversals</span>.

2.  Modify the values and press <span class="guibutton">Ok</span>.

    Test your tutor to see if the change has the desired effect on your tutor's behavior.

------------------------------------------------------------------------

|                                          |                                       |                        |
|------------------------------------------|---------------------------------------|------------------------|
| [Prev](using_CTAT-example-tracing.html)  | [Up](using_CTAT-example-tracing.html) |  [Next](annotate.html) |
| 3. Example-tracing Tutors                | [Home](index.html)                    |  3.3. Annotate         |


