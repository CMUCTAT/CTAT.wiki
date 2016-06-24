#Component Overview

##Parameters of all tutorable components

-   **Show Hint Highlight**, Whether or not the component becomes highlighted when a hint is displayed that corresponds to the component

-   **Tutor Component**, Options are Tutor, Tutor but no visual feedback, or Do not tutor. With Tutor, a component is both highlighted or its text turns red or green after the student     interacts with it. When set to Tutor but no visual feedback, the interactions cause tutoring to occur within CTAT, but no visual feedback appears in Flash. The component lock, however, on a correct attempt, and hint requests concerning that component will appear.     With Do not tutor, the component acts as if it were a standard Flash component: interacting with the component does not trigger example-tracing to occur within CTAT, nor does it show visual feedback or lock.

-   **Disable on Correct**, Controls whether or not the component will lock after a correct attempt. Note that this parameter will override the setting in the behavior graph Lock Widgets on Correct Action. Both default to true. If a behavior graph is set to suppress    feedback, the component will never lock regardless of this parameter's setting.

##Parameters of all components with visible text

-   Font Bold
-   Font Face
-   Font Italic
-   Font Size
-   Font Underlined
-   Text Align, Options are Left, Right, Center, and Justified
-   Text Color

##Parameters of all text input components

-   Background Color
-   Disabled Background Color
-   Disabled Text Color

##Standard Components
For detailed usage information on these components, click the component name. 

### [CTATAudioButton](https://github.com/CMUCTAT/CTAT/wiki/CTATAudioButton)

![Image of CTAT Audio Button](http://ctat.pact.cs.cmu.edu/images/commaudiobutton-as3.png)

Quick Example:

`<div id="audiobutton" class="CTATAudioButton" data-ctat-src="https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcTXZFc2hHZUx5VW8">Listen</div>`


### [CTATButton](https://github.com/CMUCTAT/CTAT/wiki/CTATButton)

![Image of CTAT Button](http://ctat.pact.cs.cmu.edu/images/commbutton-html.png)

Quick Example:

`<div id="button" class="CTATButton">Click Me</div>`

### [CTATDragNDrop](https://github.com/CMUCTAT/CTAT/wiki/CTATDragNDrop)

![Image of Drag n Drop](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcMmJsaTVGNGEwSDg)

Quick Example

`<div id="source" name="dndtest" class="CTATDragNDrop">`
 `<div id="dndtext1">Drag Me</div>`
 `<div id="dndtext2">Drag Me Too</div>`
`</div>`

### [CTATDoneButton](https://github.com/CMUCTAT/CTAT/wiki/CTATDoneButton)

![Image of CTAT Done Button](http://ctat.pact.cs.cmu.edu/images/commdonebutton-as3.png)

Quick Example:

`<div id="done" class="CTATDoneButton">Done</div>`

### [CTATGroupingComponent](https://github.com/CMUCTAT/CTAT/wiki/CTATGroupingComponent)

Quick Example:

`<div id="groupA" class="CTATGroupingComponent">Done</div>`

### [CTATHintButton](https://github.com/CMUCTAT/CTAT/wiki/CTATHintButton)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commhintbutton-as3.png)

Quick Example:

`<div id="hint" class="CTATHintButton">Hint</div>`

### [CTATHintWindow](https://github.com/CMUCTAT/CTAT/wiki/CTATHintWindow)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commhintwindow-as3.png)

Quick Example:

`<div id="hintwindow" class="CTATHintWindow">`
`</div>`

### [CTATNumberLine](https://github.com/CMUCTAT/CTAT/wiki/CTATNumberLine)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commnumberline-as3.png)

Quick Example:

`<div id="numberline" class="CTATNumberLine">`
`</div>`

### [CTATSkillWindow](https://github.com/CMUCTAT/CTAT/wiki/CTATSkillWindow)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commskillwindow-as3.png)

Quick Example:

`<div id="skillwindow" class="CTATSkillWindow">`
`</div>`

### [CTATTable](https://github.com/CMUCTAT/CTAT/wiki/CTATTable)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commtable-as3.png)

Quick Example:

`<div id="table" class="CTATTable" data-num-rows="3" data-num-cols="2">`
`</div>`

### [CTATTextArea](https://github.com/CMUCTAT/CTAT/wiki/CTATTextArea)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commtextarea-as3.png)

Quick Example:

`<div id="textarea" class="CTATTextArea">`
`</div>`

### [CTATTextInput](https://github.com/CMUCTAT/CTAT/wiki/CTATTextInput)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commtextinput-as3.png)

Quick Example:

`<div id="textinput" class="CTATTextInput">`
`</div>`

### [CTATTextField](https://github.com/CMUCTAT/CTAT/wiki/CTATTextField)

Note: this is the component to use for Tutor controlled text that should be static for a student. It is also the text component that can display HTML. Yes, it does understand all of the various tutoring options, but they are unlikely to be used as the text itself is not modifiable by students by default, but there is a way to make it editable via css.

Quick Example

`<div id="textfield" class="CTATTextField">`
`</div>`

### [CTATVideo](https://github.com/CMUCTAT/CTAT/wiki/CTATVideo)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commvideo-as3.png)

Quick Example:

`<div id="videoplayer" class="CTATVideo" src="https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYceWtUUE9LTUtWZ28">`
`</div>`

### [CTATCheckBox](https://github.com/CMUCTAT/CTAT/wiki/CTATCheckBox) and  [CTATRadioButton](https://github.com/CMUCTAT/CTAT/wiki/CTATRadioButton)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commcheckbox-as3.png)

```
<div>RadioButtons:
  <div id="rb1" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Nope</div>
  <div id="rb2" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Yes</div>
  <div id="rb3" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Never</div>
</div>
```

### [CTATComboBox](https://github.com/CMUCTAT/CTAT/wiki/CTATComboBox)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commcombobox-as3.png)

Use the <option> tag to list options. Quick Example:

```
<div id="combo" class="CTATComboBox" style="margin:5px; display: inline-block;">
  <option>----</option>
  <option>select</option>
  <option>do not select</option>
</div>
```

### [CTATFractionBar](https://github.com/CMUCTAT/CTAT/wiki/CTATFractionBar)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commfractionbar-as3.png)

Quick Example:

`<div id="fb" class="CTATFractionBar" data-ctat-value="1/3+1/3+(0*1/3)" style="margin:5px; display: inline-block;"></div>`

### [CTATPieChart](https://github.com/CMUCTAT/CTAT/wiki/CTATPieChart)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commpiechart-as3.png)

Quick Example:

`<div id="pc" class="CTATPieChart" data-ctat-value="1/3+1/3+(0*1/3)" style="margin:5px; display: inline-block;"></div>`

### [CTATSubmitButton](https://github.com/CMUCTAT/CTAT/wiki/CTATSubmitButton)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commsubmitimagebutton-as3.png)

Quick Example:

`<div id="fb_submit" class="CTATSubmitButton" data-ctat-target="fb" style="display:inline-block;">Submit Fraction Bar</div>`

### [CTATJumble](https://github.com/CMUCTAT/CTAT/wiki/CTATJumble)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commjumble-as3.png)

Quick Example:

```
<div id="jumble" class="CTATJumble" style="margin:5px; display: inline-block;">
  <div id="item1">a</div>
  <div id="item2">brown</div>
  <div id="item3">quick</div>
  <div id="item4">fox</div>
</div>
```

Note: this component is still in development as the interaction in HTML is a bit different than in Flash.

<a href="https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics">Next Topic \>\> </a>