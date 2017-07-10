This page details the ways in which rule authors can organize production rule models for the JavaScript rule tracer, as well as options for configuring the rule engine and interacting with it at run-time.  For information on writing rules see [this site](http://noolsjs.com/#defining-rule) (Note that only the nools DSL syntax is used for CTAT Rule Tracer models).

### Model Structure
For any non-trivial model, it's a good idea to break up the model definition into multiple different files.  This makes models easier to understand and maintain, and allows authors to re-use the same sets of rules and types with different initial problem states.  A given model can be broken up into any number of files, but there are four general kinds of file to consider when writing a model:  
  * Rule File: all of the rule and function definitions for the model
  * Types File: type definitions for the model
  * Problem File: any necessary problem-specific information
  * Skills File: skill definitions and rule-to-skill mappings for the model  

A typical problem might consist of these four files organized like so: **problem_file**(imports **skills_file** and **rule_file** (imports **types_file**))

### Initializing Working Memory
Authors will usually want to have the working memory of the rule engine be in a particular state when a problem is begun.  This can be accomplished using a "bootstrap" rule, or a rule which fires immediately when the model is loaded and then initializes the problem state in its right-hand side.  For example, the bootstrap rule of an addition problem might look like:  
````
rule bootstrap {  
    when {  
      // assume addend1 and addend2 are global variables defined in a problem-specific file which imports this model
      a1: Number from addend1;  
      a2: Number from addend2;  
    }  
    then {  
      assert(new Addend(a1));  
      assert(new Addend(a2));  

      //and so on...
    }  
}
````  
For a model with no given values, the following "when" block can be used instead: 
````
when {
  b: Boolean b === true from true;
}
```` 

### Configuring Model Behavior

Authors can use the `setProblemAttribute(<attribute>, <value>)` function from inside a bootstrap rule to control how the rule engine behaves.  The valid attributes are listed in the table below:  
<table>
  <th>
    <td> Name </td>
    <td> Values </td>
    <td> Description </td>
    <td> Default </td> 
  </th>
  <tr>
    <td>"use_backtracking"</td>
    <td>true, false</td>
    <td>Whether the model should use backtracking when searching for a match</td>
    <td>false</td>
  </tr>
</table>
