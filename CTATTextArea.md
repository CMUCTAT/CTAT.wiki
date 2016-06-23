# CTATTextArea
This uses a `<textarea>` as its base and is meant be used for larger text entry. This component will not submit when enter is pressed so that students can naturally enter multi-line text.

## Code
````html
<div id="textarea" class="CTATTextArea"></div>
````

## Running Example
TBD

## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name.
+ `class`: *Required.*  The class list, must include `CTATTextArea` and no other CTAT\<component\> classes.
+ `data-ctat-enabled`: `true` or `false`. Default is `true`. Controls if the component will accept student interaction.
+ `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true`. Determines if grading feedback is shown on the component. This attribute is ignored if `data-ctat-tutor="false"`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.

## Action-Input
In addition to the common Actions listed in [Often Used TPAs](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#often-used-tpas) this component supports the following actions:

| Action | Input | Notes |
|:--:|:--:|:--|
| UpdateTextArea | a string | Modifies the text |

## Styling
````css
.CTATTextArea { display: inline-block; }
.CTATTextArea>textarea {
	overflow: hidden;
	resize: none;
	width: inherit;
	height: inherit;
}
````