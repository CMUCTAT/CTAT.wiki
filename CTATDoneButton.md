# CTATDoneButton

This is a special component and should always be included in a CTAT tutor. It is used by a user to indicate that they believe they are done with the current tutor. The tutoring service will then check if the user has completed a sufficient number of steps and if they have, it perform end of problem steps which might include things like moving on to the next problem.

## Code
````html
<div id="done" class="CTATDoneButton"></div>
````

## Running Example
TBD

## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name. The id `done` is recommended.
+ `class`: *Required.*  The class list, must include `CTATDoneButton`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.

The label text can be modified by changing the text in the Language Pack. Do not add anything to the content of the CTATDoneButton \<div\>.

## Action-Input
| Action | Input | Notes |
|:--:|:--:|:--|
| ButtonPressed | -1 | |
