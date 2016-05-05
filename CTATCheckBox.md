# CTATCheckBox

## Code
````html
<div id="cb1" name="checkBoxGroup" class="CTATCheckBox">CTAT Rocks!</div>
````

## Running Example
TBD

## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name.
+ `class`: *Required.*  The class list, must include `CTATCheckBox`.
+ `name`: *Optional but highly recomended.* All CTATCheckBoxes that share the same name attribute are graded together.
+ `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true`. Determines if grading feedback is shown on the component. This attribute is ignored if `data-ctat-tutor="false"`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.
+ `data-ctat-label-placement`: one of "left", "bottom", "top", or "right". Default is "right". The label designated by the contents of this \<div\> is placed in the corresponding position relative to the check box.

To add a label, insert text inside the \<div\>. In the example above, the label would be "CTAT Rocks!"