# Component Overview
## Table of Contents
1. [Standard Components](#standard-components)
1. [Parameters of all tutorable components](#parameters-of-all-tutorable-components)

Below are the HTML components provided by CTAT. Each shows a small snippet of HTML code to give you an idea of how to define the components in an .html file if you are creating an interface manually rather than using the CTAT HTML Editor.
The parameters section shows the attributes you can set in HTML on a CTAT component that are common to all components.

## Standard Components
For detailed usage information on these components, click the component name. 

### [CTATAudioButton](https://github.com/CMUCTAT/CTAT/wiki/CTATAudioButton)

![Image of CTAT Audio Button](http://ctat.pact.cs.cmu.edu/images/commaudiobutton-as3.png)

Quick Example:

`<div id="audiobutton" class="CTATAudioButton" data-ctat-src="https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcTXZFc2hHZUx5VW8">Listen</div>`


### [CTATButton](https://github.com/CMUCTAT/CTAT/wiki/CTATButton)

![Image of CTAT Button](http://ctat.pact.cs.cmu.edu/images/commbutton-html.png)

Quick Example:

`<div id="button" class="CTATButton">Click Me</div>`

### [CTATCheckBox](https://github.com/CMUCTAT/CTAT/wiki/CTATCheckBox)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commcheckbox-as3.png)

Quick Example:
```
<div>CheckBoxes:
  <div id="op1" class="CTATCheckBox" name="cbGroup" style="margin:5px; display: inline-block;">Option 1</div>
  <div id="op2" class="CTATCheckBox" name="cbGroup" style="margin:5px; display: inline-block;">Option 2</div>
</div>
```

### [CTATComboBox](https://github.com/CMUCTAT/CTAT/wiki/CTATComboBox)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commcombobox-as3.png)

Use the `data-ctat-labels` attribute to list options. 

Quick Example:
```
<div id="comboA" class="CTATComboBox"
     data-ctat-labels="----,yes,no,maybe">
</div>
```
### [CTATDoneButton](https://github.com/CMUCTAT/CTAT/wiki/CTATDoneButton)

![Image of CTAT Done Button](http://ctat.pact.cs.cmu.edu/images/commdonebutton-as3.png)

Quick Example:

`<div id="done" class="CTATDoneButton"></div>`

### [CTATDragNDrop](https://github.com/CMUCTAT/CTAT/wiki/CTATDragNDrop)

![Image of Drag n Drop](http://ctat.pact.cs.cmu.edu/images/wiki/dnd.gif)

Quick Example

```
<div id="source" name="dndtest" class="CTATDragNDrop">
   <div id="dndtext1">Drag Me</div>
   <div id="dndtext2">Drag Me Too</div>
</div>
```

### [CTATFractionBar](https://github.com/CMUCTAT/CTAT/wiki/CTATFractionBar)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commfractionbar-as3.png)

Quick Example:

```
<div id="fb" class="CTATFractionBar" data-ctat-value="1/3+1/3+(0*1/3)" 
     style="margin:5px; display: inline-block;">
</div>
```

### [CTATGroupingComponent](https://github.com/CMUCTAT/CTAT/wiki/CTATGroupingComponent)

Quick Example:

```
<div>
  <div id="input1" class="CTATTextInput"></div>
  <div id="input2" class="CTATTextInput"></div>
  <div id="groupA" class="CTATGroupingComponent" 
     data-ctat-componentlist="input1,input2">
  </div>
</div>
```

### [CTATHintButton](https://github.com/CMUCTAT/CTAT/wiki/CTATHintButton)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commhintbutton-as3.png)

Quick Example:

`<div id="hint" class="CTATHintButton"></div>`

### [CTATHintWindow](https://github.com/CMUCTAT/CTAT/wiki/CTATHintWindow)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commhintwindow-as3.png)

Quick Example:

```
<div id="hintwindow" class="CTATHintWindow">
</div>
```

### [CTATJumble](https://github.com/CMUCTAT/CTAT/wiki/CTATJumble)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commjumble-as3.png)

> **Note**
>
> This component is still in development as the interaction in HTML is a bit different than in Flash.

Quick Example:
```
<div id="jumble" class="CTATJumble" style="margin:5px; display: inline-block;">
  <div id="item1">a</div>
  <div id="item2">brown</div>
  <div id="item3">quick</div>
  <div id="item4">fox</div>
</div>
```

### [CTATNumberLine](https://github.com/CMUCTAT/CTAT/wiki/CTATNumberLine)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commnumberline-as3.png)

Quick Example:

```
<div id="numberline" class="CTATNumberLine" data-ctat-minimum="-2" data-ctat-maximum="2">
</div>
```

### [CTATNumericStepper](https://github.com/CMUCTAT/CTAT/wiki/CTATNumericStepper)

Quick Example:

```
<div id="stepper" class="CTATNumericStepper" value="1" min="0" max="10" step="0.5">
</div>
```

### [CTATPieChart](https://github.com/CMUCTAT/CTAT/wiki/CTATPieChart)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commpiechart-as3.png)

Quick Example:

```
<div id="pc" class="CTATPieChart" data-ctat-value="1/3+1/3+(0*1/3)" 
     style="margin:5px; display: inline-block;">
</div>
```

### [CTATRadioButton](https://github.com/CMUCTAT/CTAT/wiki/CTATRadioButton)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commradiobutton-as3.png)

Quick Example:

```
<div>RadioButtons:
  <div id="rb1" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Option 1</div>
  <div id="rb2" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Option 2</div>
  <div id="rb3" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Option 3</div>
</div>
```

### [CTATSkillWindow](https://github.com/CMUCTAT/CTAT/wiki/CTATSkillWindow)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commskillwindow-as3.png)

Quick Example:

```
<div id="skillwindow" class="CTATSkillWindow">
</div>
```

### [CTATSubmitButton](https://github.com/CMUCTAT/CTAT/wiki/CTATSubmitButton)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commsubmitimagebutton-as3.png)

Quick Example:

```
<div id="fb_submit" class="CTATSubmitButton" data-ctat-target="fb" 
     style="display:inline-block;">Submit Fraction Bar</div>
```

### [CTATTable](https://github.com/CMUCTAT/CTAT/wiki/CTATTable)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commtable-as3.png)

Quick Example:

```
<div id="table" class="CTATTable" data-num-rows="3" data-num-cols="2" 
     data-ctat-has-header="true">
</div>
```

### [CTATTextArea](https://github.com/CMUCTAT/CTAT/wiki/CTATTextArea)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commtextarea-as3.png)

Quick Example:

```
<div id="textarea" class="CTATTextArea">
</div>
```

### [CTATTextInput](https://github.com/CMUCTAT/CTAT/wiki/CTATTextInput)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commtextinput-as3.png)

Quick Example:

```
<div id="textinput" class="CTATTextInput">
</div>
```

### [CTATTextField](https://github.com/CMUCTAT/CTAT/wiki/CTATTextField)

> **Note**
>
> This is the component to use for Tutor controlled text that should be static for a student. It is also the text 
> component that can display HTML. Yes, it does understand all of the various tutoring options, but they are unlikely 
> to be used as the text itself is not modifiable by students by default, but there is a way to make it editable via 
> css.

Quick Example

`<div id="textfield" class="CTATTextField">Some text</div>`

### [CTATVideo](https://github.com/CMUCTAT/CTAT/wiki/CTATVideo)

![Image of Yaktocat](http://ctat.pact.cs.cmu.edu/images/commvideo-as3.png)

Quick Example:

`<div id="videoplayer" class="CTATVideo" src="https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYceWtUUE9LTUtWZ28">`
`</div>`

## Parameters of all tutorable components

- `data-ctat-enabled`: `true` or `false`. Default is `true`. Controls if the component will accept student interaction.

- `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.

- `data-ctat-show-feedback`: `true` or `false`. Default is `true` unless `data-ctat-tutor="false"`. Determines if grading feedback is shown on the component. 

- `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.

- `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.


<a href="https://github.com/CMUCTAT/CTAT/wiki/Examples">Next Topic \>\> </a>