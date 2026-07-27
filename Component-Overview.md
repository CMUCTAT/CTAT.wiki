# HTML Component Overview
## Table of Contents
1. [CTAT HTML Components](#ctat-html-components)
1. [Parameters of all tutorable components](#parameters-of-all-tutorable-components)

This page provides a quick introduction to the HTML components provided by CTAT and the parameters common to those components that provide tutoring. Several templates for HTML interfaces are available in the [Templates/mathtutor_templates](https://github.com/CMUCTAT/CTAT/tree/master/Templates/mathtutor_templates) folder in the code section of this repository.

## CTAT HTML Components
CTAT provides a set of CTAT-enabled HTML components for use in tutors. Components that are _tutorable_ allow you to model actions a student must do to complete a problem, while those that are _not tutorable_ provide support for tutorable actions. For detailed usage information on these components, click on the component name.

> **Note**
>
> Tutorable components can have tutoring disabled if desired. For example, the [CTATVideo](#ctatvideo) component is often used untutored (that is, student interactions with the component are not evaluated for correctness), but interactions are still logged.

All of the CTAT components are available in the CTAT HTML Editor. In the descriptions below, each shows a small snippet of HTML code to give you an idea of how the component is defined in an .html file. 

### [[CTATAudioButton]]
A button that plays an audio clip when clicked. The [CTATVideo](#ctatvideo) component can also play audio clips. _Tutorable_

![Image of CTAT Audio Button](http://ctat.pact.cs.cmu.edu/images/commaudiobutton-as3.png)

Quick Example:
```html
<div id="audiobutton" class="CTATAudioButton" 
     data-ctat-src="Assets/bonjour.mp3">Listen</div>
```

### [[CTATButton]]
A clickable button. _Tutorable_

![Image of CTAT Button](http://ctat.pact.cs.cmu.edu/images/commbutton-html.png)

Quick Example:
```html
<div id="button" class="CTATButton">Click Me</div>
```

### [CTATCheckBox](https://github.com/CMUCTAT/CTAT/wiki/CTATCheckBox)
A box with a label; the box can be checked or unchecked. _Tutorable_

![Image of CTATCheckBox](http://ctat.pact.cs.cmu.edu/images/commcheckbox-as3.png)

Quick Example:
```html
<div>CheckBoxes:
  <div id="op1" class="CTATCheckBox" name="cbGroup" style="margin:5px; display: inline-block;">Option 1</div>
  <div id="op2" class="CTATCheckBox" name="cbGroup" style="margin:5px; display: inline-block;">Option 2</div>
</div>
```

### [[CTATComboBox]]
A drop-down list of items, one of which can be selected. _Tutorable_

![Image of CTATComboBox](http://ctat.pact.cs.cmu.edu/images/commcombobox-as3.png)

Use the `data-ctat-labels` attribute to list options. 

Quick Example:
```html
<div id="comboA" class="CTATComboBox"
     data-ctat-labels="----,yes,no,maybe">
</div>
```

### [[CTATDoneButton]]
A button used by the student to signal that they have completed a problem. _Tutorable_

![Image of CTAT Done Button](http://ctat.pact.cs.cmu.edu/images/commdonebutton-as3.png)

Quick Example:
```html
<div id="done" class="CTATDoneButton"></div>
```

### [[CTATDragNDrop]]
A component designed to support the sorting of items from one bucket into other buckets. _Tutorable_

![Image of Drag n Drop](http://ctat.pact.cs.cmu.edu/images/wiki/dnd.gif)

Quick Example
```html
<div id="source" name="dndtest" class="CTATDragNDrop">
   <div id="dndtext1">Drag Me</div>
   <div id="dndtext2">Drag Me Too</div>
</div>
```

### [[CTATFractionBar]]
A component for visualizing and manipulating fractions. _Tutorable_

![Image of CTATFractionBar](http://ctat.pact.cs.cmu.edu/images/commfractionbar-as3.png)

Quick Example:
```html
<div id="fb" class="CTATFractionBar" data-ctat-value="1/3+1/3+(0*1/3)" 
     style="margin:5px; display: inline-block;">
</div>
```

### [[CTATGroupingComponent]]
A component for defining a group of CTAT components that can be controlled dynamically. _Tutorable_

Quick Example:
```html
<div>
  <div id="input1" class="CTATTextInput"></div>
  <div id="input2" class="CTATTextInput"></div>
  <div id="groupA" class="CTATGroupingComponent" 
     data-ctat-componentlist="input1,input2">
  </div>
</div>
```

### [[CTATHintButton]]
A button the student uses to request a hint on a given step in a problem. _Not tutorable_

![Image of CTATHintButton](http://ctat.pact.cs.cmu.edu/images/commhintbutton-as3.png)

Quick Example:
```html
<div id="hint" class="CTATHintButton"></div>
```

### [[CTATHintWindow]]
A text area where hints and error messages are displayed to the student. _Not tutorable_

![Image of CTATHintWindow](http://ctat.pact.cs.cmu.edu/images/commhintwindow-as3.png)

Quick Example:
```html
<div id="hintwindow" class="CTATHintWindow">
</div>
```

### [[CTATImageButton]]
A button that displays images based on the state of the button: a default image, a hover image, a click image, and a disabled image. _Tutorable_

Quick Example:
```html
<div id="instructions" class="CTATImageButton" 
     data-ctat-image-default="Assets/Instructions-Default.png" 
     data-ctat-image-clicked="Assets/Instructions-Click.png" 
     data-ctat-image-hover="Assets/Instructions-Hover.png" 
     data-ctat-image-disabled="Assets/Instructions-Disabled.png" >
</div>
```

### [[CTATJumble]]
A component for re-ordering the items it contains. _Tutorable_

![Image of CTATJumble](http://ctat.pact.cs.cmu.edu/images/commjumble-as3.png)

> **Note**
>
> This component is still in development as the interaction in HTML is a bit different than in Flash.

Quick Example:
```html
<div id="jumble" class="CTATJumble" style="margin:5px; display: inline-block;">
  <div id="item1">a</div>
  <div id="item2">brown</div>
  <div id="item3">quick</div>
  <div id="item4">fox</div>
</div>
```

### [[CTATLLMInput]]

### [CTATLLMTextArea](https://github.com/CMUCTAT/CTAT/wiki/CTATLLMInput)

### [[CTATNLPInput]]
A component that submits a student's text input string for evaluation by an external server process. The server must accept an HTTP request whose data typically includes the student's text. The return text from the server, which typically includes an evaluation or other characterization of the student's text, becomes the `input` element of the `selection-action-input` tuple submitted to the CTAT tutor (example-tracing or rule-based) for evaluation.

![Image of CTATTextInput](http://ctat.pact.cs.cmu.edu/images/commtextinput-as3.png)

Quick Example:
```html
<div id="NLPResponse" class="CTATNLPInput" data-ctat-nlp-url="http://localhost:3001/echo"></div>
```

### [[CTATNumberLine]]
A component for visualizing and manipulating a number line. _Tutorable_

![Image of CTATNumberLine](http://ctat.pact.cs.cmu.edu/images/commnumberline-as3.png)

Quick Example:
```html
<div id="numberline" class="CTATNumberLine" data-ctat-minimum="-2" data-ctat-maximum="2">
</div>
```

### [[CTATNumericStepper]]
A number only text input. _Tutorable_

![Image of CTATNumericStepper](http://ctat.pact.cs.cmu.edu/images/wiki/ctat-numeric-stepper.png)

Quick Example:
```html
<div id="minStepper" class="CTATNumericStepper" value="0" min="0" max="10" step="0.5">
</div>
```

### [[CTATPieChart]]
A component for visualizing and manipulating a pie chart. _Tutorable_

![Image of CTATPieChart](http://ctat.pact.cs.cmu.edu/images/commpiechart-as3.png)

Quick Example:
```html
<div id="pc" class="CTATPieChart" data-ctat-value="1/3+1/3+(0*1/3)" 
     style="margin:5px; display: inline-block;">
</div>
```

### [[CTATRadioButton]]
A circular button with a label; the button can be selected or unselected. When used in a group, only one button in the group can be selected. _Tutorable_

![Image of CTATRadioButton](http://ctat.pact.cs.cmu.edu/images/commradiobutton-as3.png)

Quick Example:
```html
<div>RadioButtons:
  <div id="rb1" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Option 1</div>
  <div id="rb2" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Option 2</div>
  <div id="rb3" class="CTATRadioButton" name="rbGroup" style="margin:5px; display: inline-block;">Option 3</div>
</div>
```

### [[CTATSkillWindow]]
A component for displaying skills to students. _Not tutorable_

![Image of CTATSkillWindow](http://ctat.pact.cs.cmu.edu/images/commskillwindow-as3.png)

Quick Example:
```html
<div id="skillwindow" class="CTATSkillWindow">
</div>
```

### [[CTATSubmitButton]]
A button used in conjunction with other components for submitting input in those components. _Tutorable_

![Image of CTATSubmitButton](http://ctat.pact.cs.cmu.edu/images/commsubmitimagebutton-as3.png)

Quick Example:
```html
<div id="fb_submit" class="CTATSubmitButton" data-ctat-target="fb" 
     style="display:inline-block;">Submit Fraction Bar</div>
```

### [[CTATTable]]
A table (with optional header row) made up of [[CTATTextArea]] components. _Tutorable_

![Image of CTATTable](http://ctat.pact.cs.cmu.edu/images/commtable-as3.png)

Quick Example:
```html
<div id="table" class="CTATTable" data-num-rows="3" data-num-cols="2" 
     data-ctat-has-header="true">
</div>
```

### [[CTATTextArea]]
A multi-line text input. _Tutorable_

![Image of CTATTextArea](http://ctat.pact.cs.cmu.edu/images/commtextarea-as3.png)

Quick Example:
```html
<div id="textarea" class="CTATTextArea">
</div>
```

### [[CTATTextInput]]
A single-line text input. _Tutorable_

![Image of CTATTextInput](http://ctat.pact.cs.cmu.edu/images/commtextinput-as3.png)

Quick Example:
```html
<div id="textinput" class="CTATTextInput">
</div>
```

### [[CTATTextField]]
A component for displaying static text in an HTML student interface. The text can include HTML markup. _Not tutorable_

![Image of CTATTextField](http://ctat.pact.cs.cmu.edu/images/wiki/ctat-text-field.png)

> **Note**
>
> By design, the text is not modifiable by students (**not tutorable**), but it can be controlled (set or modified) by the tutor.

Quick Example
```html
<div id="textfield" class="CTATTextField">
 Add the fractions <b>1/3</b> and <b>2/5</b>. Be sure to <i>simplify</i> the answer.
</div>
```

### [[CTATVideo]]
A component that plays a video or audio clip. _Tutorable_

![Image of CTATVideo](http://ctat.pact.cs.cmu.edu/images/commvideo-as3.png)

Quick Example:
```html
<div id="videoplayer" class="CTATVideo" 
     src="Assets/lcpid.mp4">
</div>
```

## Parameters of all tutorable components
Any CTAT component that can be tutored supports a common set of parameters. You can set these in the Properties panel of the CTAT HTML Editor for any tutorable component. If you are not using the editor, you can set the corresponding attributes in HTML.

- **ID**: (_Required_) The name of the component; must be a valid HTML id name. The HTML editor generates a unique default value, but you should change this to something meaningful for your tutor ("problemStatement", "givenAddend1", etc.).
  - HTML attribute: `id`.
- **Enabled**: Controls if the component will accept student interaction, such as clicking or typing input.
  - HTML attribute: `data-ctat-enabled`. Value can be `true` or `false`; default is `true`.
- **Tutored**: Controls if direct actions on the component trigger evaluation. If enabled, example-tracing occurs within CTAT after the student interacts with it. If disabled, the component acts as if it were a standard HTML component: interacting with the component does not trigger tracing.
  - HTML attribute: `data-ctat-tutor`. Value can be `true` or `false`; default is `true`.
- **Show Feedback**: Controls if correct/incorrect feedback is shown on the component. If enabled, the component or its text turns red or green after the student interacts with it. If disabled, the component does not show visual feedback.
  - HTML attribute: `data-ctat-show-feedback`. Value can `true` or `false`; default is `true` unless `data-ctat-tutor="false"`. 
- **Show Highlight**: Controls if hint highlighting is shown on the component. If enabled, the component becomes highlighted in yellow when a hint corresponding to the component is displayed.
  - HTML attribute: `data-ctat-show-hint-highlight`. Value can be `true` or `false`, default is `true`. 
- **Disable on Correct**: Controls whether or not the component will lock after a correct attempt. Note that this parameter will override the **Lock Widgets on Correct Action** setting in the behavior graph. Both default to true. If a behavior graph is set to hide feedback, the component will never lock regardless of this parameter's setting.
  - HTML attribute: `data-ctat-disable-on-correct`. Value can be `true` or `false`; default is `true`. 

