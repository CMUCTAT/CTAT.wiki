# CTATFractionBar
A component for visualizing and manipulating fractions. This displays a rectangular area that can be subdivided into fractional parts of the whole area.

## Code
````html
<div id="fraction_bar" class="CTATFractionBar"
     data-ctat-value="1/2+1/4+(0*1/8)"></div>
````

## Running Example
[CTATFractionBar Example](https://rawgit.com/CMUCTAT/CTAT/master/Examples/CTATFractionBar.html)


## Attributes and Settings
+ `id`: *Required.* The name of the component, must be a valid html id name.
+ `class`: *Required.*  The class list, must include CTATFractionBar.
+ `data-ctat-tutor`: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading.
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true`. Determines if grading feedback is shown on the component. This attribute is ignored if `data-ctat-tutor="false"`.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.
+ `data-ctat-value`: A string representation of fractions. Default is "1/2+1/4+(0*1/8)".
+ `data-ctat-ctrl-denominator`:
+ `data-ctat-ctrl-numerator`:
+ `data-ctat-ctrl-partition`:
+ `data-ctat-fraction-labels`:

The format of the value attribute and the Input of `SetPieces` uses an algebraic style notation were fractions are represented by `numerator`/`denominator`. Multiplying by zero (eg) `(0*1/8)` will add an unselected piece of the given fraction size. Multiple pieces can be displayed by using a `+` between each fraction. 

## Action-Input
| Action | Input | Notes |
|:--:|:--:|:--|
| SetPieces | a fraction string | See above for the format of this string |
| AddPiece | a fraction string | |
| set_denominator | ||
| set_number_pieces | ||
## Styling