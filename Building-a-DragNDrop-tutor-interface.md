## Building a DragNDrop tutor interface in the CTAT HTML editor
This section will walk you through the steps in the HTML editor to create an example interface using the [[CTATDragNDrop]] component. The drag-and-drop portion of the tutor will be made up of two drag-and-drop components, one submit button, and three text fields. The interface will also contain a hint widget for displaying feedback and a text field to define the task for the student.

A drag-and-drop component can be either tutored or untutored. If the component is set to be tutored, items dropped into it are evaluated immediately. This might be desirable if the correct step requires that only one item be moved, but if the correct step requires more than one item to be moved, you should make the drag-and-drop untutored and use a Submit button to evaluate the items it contains all together. Following the steps below, you will create an interface that uses untutored drag-and-drop components with a Submit button similar to the one shown here:

![DragNDrop](http://ctat.pact.cs.cmu.edu/images/wiki/dnd-tutorial.png)

_Figure: DragNDrop tutor interface for sorting odd numbers_

### Create DragNDrop components
In a new interface, add the first drag-and-drop component. This drag-and-drop will be the starting container for items to be sorted. In the the Properties panel:
1. Set the **ID** attribute to "source",
1. Uncheck the **Tutored** check box, and
1. Set the **Group Name** to "group1".

![DragNDrop attributes](http://ctat.pact.cs.cmu.edu/images/wiki/dnd-attributes-tutorial.png)

_Figure: DragNDrop attributes for source drag-and-drop_

Add a second drag-and-drop component. This will be the destination container for items to be sorted. In the Properties panel:
1. Set the **ID** attribute to "destination",
1. Uncheck the **Tutored** check box, and
1. Set the **Group Name** to "group1".

> **Note**
>
> Drag-and-drop components _must_ have the same group name in order for items to be dragged between them. 

### Add a submit button
Add a Submit button to the interface next to the second drag-and-drop. This button will be tied to the second drag-and-drop so that evaluating the contents of the second drag-and-drop only occurs when the student clicks the submit button. In the Properties panel:
1. Set the **ID** attribute to "submit",
1. Set the **Label** to "Check".
1. Set the **Target ID** to "destination".

The **Target ID** must be set to the drag-and-drop component into which items will be dropped. There can be more than two components controlled by the same Submit button. For example, if you added a third drag-and-drop to be the destination for even numbers, you would set the **Target ID** to a comma-separated list of target IDs, e.g., "destEven,destOdd".

### Create items to be dragged
Add three Text Field components to the interface. In the Properties panel for each Text Field: 
1. Set the **ID** attribute to "item1", "item2", and "item3" respectively, and
1. Uncheck the **Tutored** check box.
   > **Note**: CTAT components contained in a drag-and-drop should _always_ be untutored.

Add the three text fields to the first drag-and-drop:
1. Double-click on each text field to set its text to "one", "two", and "three" respectively, and size each to fit the text.
1. Drag each text field into the first drag-and-drop.

### Finish and test the interface
Add a Hint Widget to the interface and a Text Field to be used as the problem statement as shown in the example interface above. Now you can run **CTAT for HTML and Flash** and launch your tutor to connect to the authoring tools and create a behavior graph.


