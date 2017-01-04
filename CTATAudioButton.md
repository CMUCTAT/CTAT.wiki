# CTATAudioButton

The CTATAudioButton is meant to deliver an audio clip to the user. The reason to use this instead of just including the clip on your page is that this button works with our tutoring service and logging facilities.

## Code

```html
<div id="audiobutton" class="CTATAudioButton"
   data-ctat-src="audio.mp3">Listen</div>
```

## Running Example
[CTATAudioButton Example](https://cdn.rawgit.com/CMUCTAT/CTAT/latest/Examples/CTATAudioButton.html)

## Attributes and Settings

+ `id`: *Required.* The name of the component, must be a valid html id name.
+ `class`: *Required.*  The class list, must include `CTATAudioButton` and no other CTAT\<component\> classes. 
+ `data-ctat-src`: *Required.*  The url of the audio file. It is suggested that mp3 files are used as they are the most supported.
+ `data-ctat-enabled`: `true` or `false`. Default is `true`. Controls if the component will accept student interaction.
+ `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true`. Determines if grading feedback is shown on the component. This attribute is ignored if `data-ctat-tutor="false"`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.

To set the label, add text or an \<img\> text to the content of the \<div\>. For example, the label on the example button above will be "Listen".

## Action-Input
In addition to the common Actions listed in [Often Used TPAs](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#often-used-tpas) this component supports the following actions:

| Action | Input | Notes |
|:--:|:--:|:--|
| play | | Starts playing the audio file specified in `data-ctat-src`. |
| pause | | Pauses playback. |
| playClip | url | Plays the file from the url using the audio button. This does not change `data-ctat-src` so subsequent play actions will start the original audio file. |
| setSource | url | Sets `data-ctat-src` to the given url. |
| setText | value (String) | Sets the button label to the given value. |

## Style
````css
.CTATAudioButton { display: inline-block; } /* size to the content of the button */
````
See [[CTATButton]] for more information on how to style this button as it uses the same CSS classes.

## Mass Production
Example for mass producing the button's audio file:
```html
<div id="audiobutton" class="CTATAudioButton"
   data-ctat-src="%(listen-src)%">Listen</div>
```
