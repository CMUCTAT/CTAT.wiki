# CTATImageButton

A button-like component. It is up to you to provide much of the styling and content for this component. It is essentially a very generic clickable CTAT component.

## Code

````html
<div id="button" class="CTATImageButton">Click Me</div>
````

## Running Example
[CTATImageButton Example](https://rawgit.com/CMUCTAT/CTAT/master/Examples/CTATImageButton.html)


## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name.
+ `class`: *Required.*  The class list, must include CTATButton.
+ `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true`. Determines if grading feedback is shown on the component. This attribute is ignored if `data-ctat-tutor="false"`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.
+ `value`: A value to be used as the input of the SAI the button produces when it is clicked. Default is "-1". In most cases, you will not need to change this. It becomes useful when using the button in conjunction with a component that has `data-ctat-ctrl-*` attributes.

To add a label, insert text inside the \<div\>. In the example above, the label would be "Click Me". To make an image button, simply insert an \<img\> tag in the \<div\>, for example:
````html
<div id="img_button" class="CTATButton"><img src="CTAT-icon.svg"/></div>
````

## Action-Input
| Action | Input | Notes |
|:--:|:--:|:--|
| ButtonPressed | value (String) | The input value is "-1" unless the `value` attribute is set. |
