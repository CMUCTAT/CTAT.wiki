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

Alternately, options can be specified in an attribute:
````html
<div id="comboA" class="CTATComboBox"
     data-ctat-labels="----,option 1,option 2"></div>
````

## Running Example
[CTATComboBox Example](https://cdn.rawgit.com/CMUCTAT/CTAT/latest/Examples/CTATComboBox.html)

## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name.
+ `class`: *Required.*  The class list, must include `CTATComboBox` and no other CTAT\<component\> classes.
+ `data-ctat-enabled`: `true` or `false`. Default is `true`. Controls if the component will accept student interaction.
+ `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true`. Determines if grading feedback is shown on the component. This attribute is ignored if `data-ctat-tutor="false"`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.
+ `data-ctat-size`: The number of items to show in the pop-up window. The default is determined by the browser.
+ `data-ctat-labels`: A string of labels to use as options, default separator is `,`  Default is an empty string.
+ `data-ctat-split-on`: The separator used for `data-ctat-labels`. Default is `,`

To add options, add new child `<option>my text</option>` items or set the `data-ctat-labels` attribute. It is recommended that only plain text is used in the options.  Both methods can be used together and if both are specified, the options in `data-ctat-labels` will be appended after any `<option>text</option>` entities.

## Action-Input
In addition to the common Actions listed in [Often Used TPAs](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#often-used-tpas) this component supports the following actions:

| Action | Input | Notes |
|:--:|:--:|:--|
| `UpdateComboBox` | label (String) |  |
| `addLabel` | label (String) | appended after any existing labels |
| `setLabels` | A string of labels to use as options | separated by `data-ctat-split-on`; default separator is `,` |

## Style
````css
.CTATComboBox { display: inline-block; }
.CTATComboBox>select { /* inherit from Component */
   width:inherit;
   height:inherit;
   color: inherit;
   font: inherit;
}
````
## Mass Production
Only combo boxes defined using the `data-ctat-labels` attribute can be mass produced.

Examples for mass producing the combo box's options:
````html
<div id="comboA" class="CTATComboBox"
     data-ctat-labels="%(comboA-ops)%"></div>
````
or
````html
<div id="comboA" class="CTATComboBox"
     data-ctat-labels="%(combo-dashes)%,%(comboA-op1)%,%(comboA-op2)%"></div>
````

