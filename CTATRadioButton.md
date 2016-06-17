# CTATRadioButton

## Code
````html
<div id="radio_button_1" class="CTATRadioButton"
     name="radio_button_group">yes</div>
<div id="radio_button_2" class="CTATRadioButton"
     name="radio_button_group">no</div>
````

## Running Example
[CTATRadioButton Example](https://rawgit.com/CMUCTAT/CTAT/master/Examples/CTATRadioButton.html)

## Attributes and Settings

## Action-Input

## Styling
See a guide like [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) for how to use flex display for various layout options. For example, override `flex-direction` to `column` to have the button above the label.
````css
.CTATRadioButton { /* Container for the button and label. */
	display: inline-flex; /* this should be either inline-flex or flex */
	align-items: center;
	flex-direction: row;
}
/* extra styling for the sub entities */
.CTATRadioButton--button {} /* Added to the generated <input> */
.CTATRadioButton--label {} /* Added to the generated <label> */
````