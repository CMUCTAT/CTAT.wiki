These functions are performing actions on the current CTAT behavior graph as side effects.

## Index

- [goToState](#gotostate)
- [goToStartState](#gotostartstate)
- [performInterfaceAction](#performinterfaceaction)

### goToState

__goToState__(_state_)
- __Arguments:__
  * _state:_ `<String>` - state name
- __Result:__ - none
- __Description:__ Moves the behavior graph to the specified state.

### goToStartState

__goToStartState__()
- __Arguments:__ - none
- __Result:__ - none
- __Description:__ Returns the behavior graph to the start state.

### performInterfaceAction

__performInterfaceAction__(_selection_, _action_, _input_)
- __Arguments:__
  * _selection:_ `<String>` - selection name
  * _action:_ `<String>` - action name
  * _input:_ `<String>` - input value
- __Result:__ - none
- __Description:__ Simulates the student preforming an interface action specified by _selection_, _action_, _input_. For more information on SAI's see [[CTAT Behavior Graphs|CTAT Behavior Graphs]].

[[Back to top|Formula Actions]]

__[[Next >> Arithmetic Expressions|Arithmetic Expressions]]__
