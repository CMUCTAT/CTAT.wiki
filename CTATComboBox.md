# CTATComboBox
A basic component which has users select one of several possible options. Note that not all options are visible unless the user clicks on the component to select one. This is often used in Cloze tasks.

## Code
````html
<div id="combo" class="CTATComboBox">
  <option>--------</option>
  <option>Insert Label 1 Text Here</option>
  <option>Insert Label 2 Text Here</option>
</div>
````

## Running Example
TBD

## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name.
+ `class`: *Required.*  The class list, must include `CTATComboBox`.
+ `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true`. Determines if grading feedback is shown on the component. This attribute is ignored if `data-ctat-tutor="false"`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.
+ `data-ctat-size`: The number of items to show in the pop-up window. The default is determined by the browser.

To add options, add new child `<option>my text</option>` items. It is recommended that only plain text is used in the options.

To use this component inline with text, add `display:inline-block;` to the style attribute.