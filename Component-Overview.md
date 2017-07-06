# HTML Component Overview
## Table of Contents
1. [CTAT HTML Components](#ctat-html-components)
1. [Parameters of all tutorable components](#parameters-of-all-tutorable-components)

Below are the HTML components provided by CTAT. Each shows a small snippet of HTML code to give you an idea of how to define the components in an .html file if you are creating an interface manually rather than using the CTAT HTML Editor.

The parameters section lists and describes the attributes you can set in HTML on a CTAT component that are common to all components that can be tutored. These parameters correspond to the properties you can set on tutorable CTAT components in the CTAT HTML Editor.

## CTAT HTML Components
For detailed usage information on these components, click the component name. 

### [[CTATAudioButton]]

![Image of CTAT Audio Button](http://ctat.pact.cs.cmu.edu/images/commaudiobutton-as3.png)

Quick Example:

`<div id="audiobutton" class="CTATAudioButton" data-ctat-src="https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcTXZFc2hHZUx5VW8">Listen</div>`


### [[CTATButton]]

![Image of CTAT Button](http://ctat.pact.cs.cmu.edu/images/commbutton-html.png)

Quick Example:

`<div id="button" class="CTATButton">Click Me</div>`

### [CTATCheckBox](https://github.com/CMUCTAT/CTAT/wiki/CTATCheckBox)

![Image of CTATCheckBox](http://ctat.pact.cs.cmu.edu/images/commcheckbox-as3.png)

Quick Example:
```
<div>CheckBoxes:
  <div id="op1" class="CTATCheckBox" name="cbGroup" style="margin:5px; display: inline-block;">Option 1</div>
  <div id="op2" class="CTATCheckBox" name="cbGroup" style="margin:5px; display: inline-block;">Option 2</div>
</div>
```

### [[CTATComboBox]]

![Image of CTATComboBox](http://ctat.pact.cs.cmu.edu/images/commcombobox-as3.png)

Use the `data-ctat-labels` attribute to list options. 

Quick Example:
```
<div id="comboA" class="CTATComboBox"
     data-ctat-labels="----,yes,no,maybe">
</div>
```
### [[CTATDoneButton]]

![Image of CTAT Done Button](http://ctat.pact.cs.cmu.edu/images/commdonebutton-as3.png)

Quick Example:

`<div id="done" class="CTATDoneButton"></div>`

### [[CTATDragNDrop]]

![Image of Drag n Drop](http://ctat.pact.cs.cmu.edu/images/wiki/dnd.gif)

Quick Example

```
<div id="source" name="dndtest" class="CTATDragNDrop">
   <div id="dndtext1">Drag Me</div>
   <div id="dndtext2">Drag Me Too</div>
</div>
```

### [[CTATFractionBar]]

![Image of CTATFractionBar](http://ctat.pact.cs.cmu.edu/images/commfractionbar-as3.png)

Quick Example:

```
<div id="fb" class="CTATFractionBar" data-ctat-value="1/3+1/3+(0*1/3)" 
     style="margin:5px; display: inline-block;">
</div>
```

### [[CTATGroupingComponent]]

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

### [[CTATHintButton]]

![Image of CTATHintButton](http://ctat.pact.cs.cmu.edu/images/commhintbutton-as3.png)

Quick Example:

`<div id="hint" class="CTATHintButton"></div>`

### [[CTATHintWindow]]

![Image of CTATHintWindow](http://ctat.pact.cs.cmu.edu/images/commhintwindow-as3.png)

Quick Example:

```
<div id="hintwindow" class="CTATHintWindow">
</div>
```

### [[CTATJumble]]

![Image of CTATJumble](http://ctat.pact.cs.cmu.edu/images/commjumble-as3.png)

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

### [[CTATNumberLine]]

![Image of CTATNumberLine](http://ctat.pact.cs.cmu.edu/images/commnumberline-as3.png)

Quick Example:

```
<div id="numberline" class="CTATNumberLine" data-ctat-minimum="-2" data-ctat-maximum="2">
</div>
```

### [[CTATNumericStepper]]

![Image of CTATNumericStepper](http://ctat.pact.cs.cmu.edu/images/wiki/ctat-numeric-stepper.png)

Quick Example:

```
<div id="minStepper" class="CTATNumericStepper" value="0" min="0" max="10" step="0.5">
</div>
```

### [[CTATPieChart]]

![Image of CTATPieChart](http://ctat.pact.cs.cmu.edu/images/commpiechart-as3.png)

Quick Example:

```
<div id="pc" class="CTATPieChart" data-ctat-value="1/3+1/3+(0*1/3)" 
     style="margin:5px; display: inline-block;">
</div>
```

### [[CTATRadioButton]]

![Image of CTATRadioButton](http://ctat.pact.cs.cmu.edu/images/commradiobutton-as3.png)

Quick Example:

```
<div>RadioButtons:
  <div id="rb1" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Option 1</div>
  <div id="rb2" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Option 2</div>
  <div id="rb3" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Option 3</div>
</div>
```

### [[CTATSkillWindow]]

![Image of CTATSkillWindow](http://ctat.pact.cs.cmu.edu/images/commskillwindow-as3.png)

Quick Example:

```
<div id="skillwindow" class="CTATSkillWindow">
</div>
```

### [[CTATSubmitButton]]

![Image of CTATSubmitButton](http://ctat.pact.cs.cmu.edu/images/commsubmitimagebutton-as3.png)

Quick Example:

```
<div id="fb_submit" class="CTATSubmitButton" data-ctat-target="fb" 
     style="display:inline-block;">Submit Fraction Bar</div>
```

### [[CTATTable]]

![Image of CTATTable](http://ctat.pact.cs.cmu.edu/images/commtable-as3.png)

Quick Example:

```
<div id="table" class="CTATTable" data-num-rows="3" data-num-cols="2" 
     data-ctat-has-header="true">
</div>
```

### [[CTATTextArea]]

![Image of CTATTextArea](http://ctat.pact.cs.cmu.edu/images/commtextarea-as3.png)

Quick Example:

```
<div id="textarea" class="CTATTextArea">
</div>
```

### [[CTATTextInput]]

![Image of CTATTextInput](http://ctat.pact.cs.cmu.edu/images/commtextinput-as3.png)

Quick Example:

```
<div id="textinput" class="CTATTextInput">
</div>
```

### [[CTATTextField]]

![Image of CTATTextField](http://ctat.pact.cs.cmu.edu/images/wiki/ctat-text-field.png)

> **Note**
>
> Use this component for text that should be static for a student. It is the text component that can display HTML. By design, the text is not modifiable by students (**not tutorable**), but it can be controlled by the tutor.

Quick Example

```html
<div id="textfield" class="CTATTextField">Add the fractions <b>1/3</b> and <b>2/5</b>. Be sure to <i>simplify</i> the answer.
</div>
```

### [[CTATVideo]]

![Image of CTATVideo](http://ctat.pact.cs.cmu.edu/images/commvideo-as3.png)

Quick Example:

`<div id="videoplayer" class="CTATVideo" src="https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYceWtUUE9LTUtWZ28">`
`</div>`

## Parameters of all tutorable components
All of the components that can be tutored support these parameters.

- `data-ctat-enabled`: `true` or `false`. Default is `true`. Controls if the component will accept student interaction.

- `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.

- `data-ctat-show-feedback`: `true` or `false`. Default is `true` unless `data-ctat-tutor="false"`. Determines if grading feedback is shown on the component. 

- `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.

- `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.
