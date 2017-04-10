# CTATDoneButton

This is a special component and should always be included in a CTAT tutor. It is used by a user to indicate that they believe they are done with the current tutor. The tutoring service will then check if the user has completed a sufficient number of steps and if they have, it perform end of problem steps which might include things like moving on to the next problem.

## Code
````html
<div id="done" class="CTATDoneButton"></div>
````

## Running Example
All of the other examples include a CTATDoneButton and one should always be included!
See [CTATRadioButton Example](https://cdn.rawgit.com/CMUCTAT/CTAT/latest/Examples/CTATRadioButton.html)

## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name. The id `done` is recommended.
+ `class`: *Required.*  The class list, must include `CTATDoneButton` and no other CTAT\<component\> classes.
+ `data-ctat-enabled`: `true` or `false`. Default is `true`. Controls if the component will accept student interaction.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.

The label text can be modified by changing the text in the Language Pack. Do not add anything to the content of the CTATDoneButton \<div\>.

## Action-Input
In addition to the common Actions listed in [Often Used TPAs](https://github.com/CMUCTAT/CTAT/wiki/Dynamic-interfaces#often-used-tpas) this component supports the following actions:

| Action | Input | Notes |
|:--:|:--:|:--|
| ButtonPressed | -1 | Selection will always be `done` |

## Styling
````css
.CTATDoneButton { /* default Done button font for that classic CTAT feel */
	font: 15px Helvetica Neue, Helvetica, Arial, sans-serif;
	width: 66px; height: 66px; /* default size */
}
.CTAT-done-button { /* for the <button> inside the CTATDoneButton */
	padding: 0;
	font: inherit;
	border-radius: 5px;
	background-color: #669900;
	border: 1px solid green;
 	cursor: pointer;
 	width: inherit;
 	height: inherit;
}
.CTAT-done-button:focus { outline: none; }
.CTAT-done-button--content { /* for the <div> inside the <button> */
	pointer-events: none;
	height: inherit;
	width: inherit;
	display: flex;
	flex-direction: column;
	justify-content: flex-end;
}
.CTAT-done-button--icon { /* for the checkmark */
	font-size: 44px;
	pointer-events: none;
	height: 75%;
}
.CTAT-done-button--text { /* for the text (eg) Done */
	flex: none;
	pointer-events: none;
	margin-bottom: 5px;
}
.CTAT-done-button--hover { /* added when hovering over the button */
	background-color: #5C8A00;
}
.CTAT-done-button--clicked { /* added when clicking the button */
	background-color: #85AD33;
}
````
To change the text used with this button, see [CTAT Advanced Topics - Internationalization Support](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#adding-internationalization-support). This Component uses the "DONE" entry.