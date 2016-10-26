# CTATDragNDrop

The basic CTATDragNDrop component is designed to support bucket sorting style tasks. Generally, you will use two or more CTATDragNDrop components to provide this basic interaction. For example, in the initial state a bunch of  objects will be in a source CTATDragNDrop and the user is asked to drag items into sink or destination buckets (more CTATDragNDrop components) based on some sort of criteria. In toy example below, the user is asked to put the blue circle into the sink bucket.

## Code
```html
<div id="source" class="CTATDragNDrop" name="DragNDropGroup">
  <div id="dndcircle" style="width:48px;height:48px;">
    <svg width="48" height="48">
       <circle cx="24" cy="24" r="20" stroke="darkblue"
              fill="blue" stroke-width="2px"/>
    </svg>
  </div>
  <div id="dndtext">Square</div>
  <img id="dndimg" src="CTAT-icon.svg"/>
  <!-- Additional non-interactive items -->
</div>
```

## Running Example
[CTATDragNDrop Example](https://cdn.rawgit.com/CMUCTAT/CTAT/v4.0.0/Examples/CTATDragNDrop.html)

## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name.
+ `class`: *Required.*  The class list, must include `CTATDragNDrop` and no other CTAT\<component\> classes. 
+ `name`: *Optional, but recomended*  CTATDragNDrops will reject drops unless the origin CTATDragNDrop has the same `name` attribute.
+ `data-ctat-enabled`: `true` or `false`. Default is `true`. Controls if the component will accept student interaction.
+ `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true`. Determines if grading feedback is shown on the component. This attribute is ignored if `data-ctat-tutor="false"`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.
+ `data-ctat-max-cardinalidy`: An integer. Default is infinity. If this component contains this number or more children, then it will reject any attempts to drop more objects into it.

To add children to a CTATDragNDrop, simply add them as child entities in the html code. You should put an `id` attribute on any of the children of the CTATDragNDrop as the `id`s are used to indicate to the tutoring service which items were dropped into the CTATDragNDrop. Just about any non-interactive html entity can be used as a child of the CTATDragNDrop. In the example above, `dndcircle`, `dndtext`, and `dndimg` are the children that users will be able to drag to another CTATDragNDrop component with a `name="DragNDropGroup"` attribute.

## Action-Input
In addition to the common Actions listed in [Often Used TPAs](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#often-used-tpas) this component supports the following actions:

| Action      | Input | Notes |
|:-----------:|:-----:|:------|
| Add         | id (String) | Move the specified item with the specified id to the selected CTATDragNDrop |
| SetChildren | list;of;ids (String) | Move the items specified in a list of ; deliminated ids to the selected CTATDragNDrop |

When CTATDragNDrop is configured with `data-ctat-tutor="true"`, it will emit a SAI every time an item is dropped into it where the Action is `Add` and the Input is the id of the item dropped.

When a [[CTATSubmitButton]] is used with a CTATDragNDrop, it will emit a SAI where the action is `SetChildren` and the Input is the list of the ids of the children sorted into alphabetical order.

## Style
````css
.CTATDragNDrop { /* Basic DragNDrop box look */
	border: 1px solid grey;
	border-radius: 5px;
}
.CTATDragNDrop--valid-drop { /* Added when the CTATDragNDrop is a valid drop */
	border: 1px dashed blue;
}
.CTATDragNDrop--item {} /* styling to apply to all dragable items */
````

## Mass Production
Only items that are CTAT components can be mass produced.

Example for mass producing CTATTextField component items contained by a CTATDragNDrop:
````html
<div id="dndSource" class="CTATDragNDrop" data-ctat-tutor="false" tabindex="4" style="width: 100px; height:150px;>
 <div id="three" class="CTATTextField" style="background-color: lightblue; width:50px;">%(dnd-op3)%</div>
 <div id="one" class="CTATTextField" style="background-color: yellow; width:50px;">%(dnd-op1)%</div>
 <div id="two" class="CTATTextField" style="background-color: lightgreen; width:50px;">%(dnd-op2)%</div>
 <div id="four" class="CTATTextField" style="background-color: pink; width:50px;">%(dnd-op4)%</div>
</div>
````

