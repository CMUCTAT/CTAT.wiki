# CTATControllerButton
This component is meant to be used in conjunction with other CTAT components to increase the types of interaction that the user can have with the associated component. This is often used with [[CTATFractionBar]], [[CTATPieChart]], and [[CTATNumberLine]]. For example, one would list the id of this component in the `data-ctat-ctrl-denominator` attribute of a [[CTATFractionBar]] to increment the denominator by the value in `data-ctat-delta`.

## Code
````html
<div id="ctr1" class="CTATControllerButton">Insert Label Text Here</div>
````

## Running Example
TBD

## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name.
+ `class`: *Required.*  The class list, must include `CTATControllerButton`.
+ `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true`. Determines if grading feedback is shown on the component. This attribute is ignored if `data-ctat-tutor="false"`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.
+ `data-ctat-delta`: the increment value for this button, its value is interpreted depending on the associated component but it is currently assumed to be a number. Default is "1".

To add a label, insert text inside the \<div\>. In the example above, the label would be "Insert Label Text Here". To make an image button, simply insert an \<img\> tag in the \<div\>, for example:
````html
<div id="img_button" class="CTATButton"><img src="CTAT-icon.svg"/></div>
````
