## Attributes and Settings
+ **ID**: (*Required*) The name of the component; must be a valid HTML id name. HTML attribute: `id`.
+ **Tutored**: `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading. HTML attribute: `data-ctat-tutor`
+ `data-ctat-show-feedback`: `true` or `false`. Default is `true` unless `data-ctat-tutor="false"`. Determines if grading feedback is shown on the component.
+ `data-ctat-show-hint-highlight`: `true` or `false`. Default is `true`. Determines if hint highlighting is shown on the component.
+ `data-ctat-disable-on-correct`: `true` or `false`. Default is `true`. Determines if the component becomes locked when it is graded as correct.
+ `data-ctat-max-cardinality`: An integer. Default is infinity. If this component contains this number or more children, then it will reject any attempts to drop more objects into it.


| Editor setting | HTML attribute | Description |
|:----------:|:------|:-------------------------|
| **ID**         | `id`  | *Required.*  The name of the component, must be a valid html id name. |
| **Enabled**    | `data-ctat-enabled`  | `true` or `false`. Default is `true`. Controls if the component will accept student interaction. |
| **Tutored** | `data-ctat-tutor` | `true` or `false`. Default is `true`. Controls if direct actions on the component trigger grading. |
| n/a            | `class` | *Required.*  The class list must include `CTATDragNDrop` and no other CTAT\<component\> classes.|
| **Group Name** | `name` | *Optional, but recommended.* Default value in editor: "DragNDropGroup". Source and destination CTATDragNDrops must have the same group name. |
| | | |
| | | |
