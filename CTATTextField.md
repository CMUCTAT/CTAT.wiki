# CTATTextField
This component is meant to display arbitrary html delivered by the tutor, it is not meant for student editing and forcing it to be student editable should be discouraged because of the potential havoc a student could inflict on the tutor.

## Code
````html
<div id="problem_statement" class="CTATTextField">Find the least common denominator.</div>
````

## Running Example
[CTATTextField Example](https://cdn.rawgit.com/CMUCTAT/CTAT/latest/Examples/CTATTextField.html)

## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name.
+ `class`: *Required.*  The class list, must include `CTATTextField` and no other CTAT\<component\> classes.
+ `data-ctat-enabled`: `true` or `false`. Default is `false`. Controls if the component will accept student interaction.
+ `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true`. Determines if grading feedback is shown on the component. This attribute is ignored if `data-ctat-tutor="false"`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.

This component is forced to be disabled initially.

## Action-Input
In addition to the common Actions listed in [Often Used TPAs](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#often-used-tpas) this component supports the following actions:

| Action | Input | Notes |
|:--:|:--:|:--|
| UpdateTextArea | a string | Modifies the text |
| UpdateTextField | a string | Modifies the text |

## Styling
````css
.CTATTextField {}
````
## Mass Production
Example for mass producing the text for a CTATTextField :
````html
<div id="problem_statement" class="CTATTextField">%(problem-text)%</div>
````