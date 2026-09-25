CTAT comes with a module that allows manipulation of algebra expressions. The module consists of a grammar and a library of functions for parsing, generating, searching, testing, comparing, and performing transformations on algebra expressions.
  
## Index

- [Algebra Language](#algebra-language)
   * [Operator precedence and associativity](#operator-precedence-and-associativity)
- [Transformation Rules](#transformation-rules)
   * [flatten](#flatten)
   * [removeIdentity](#removeidentity)
   * [computeConstants](#computeconstants)
   * [combineSimilar](#combinesimilar)
   * [expand](#expand)
   * [distribute](#distribute)
- [Functions](#functions)
  * [Basic Functions](#basic-functions)
    + [algParse](#algparse)
    + [algGetError](#alggeterror)
    + [algStringify](#algstringify)
    + [algEvaluate](#algevaluate)
    + [algSort](#algsort)
  * [Expression Inspection](#expression-inspection)
    + [algGetOperator](#alggetoperator)
    + [algGetOperators](#alggetoperators)
    + [algGetVariables](#alggetvariables)
    + [algGetOperands](#alggetoperands)
    + [algGetExpression](#alggetexpression)
  * [Expression Manipulation](#expression-manipulation)
    + [algFindExpression](#algfindexpression)
    + [algCreateExpression](#algcreateexpression)
    + [algReplaceExpression](#algreplaceexpression)
    + [algDeleteExpression](#algdeleteexpression)
  * [Expression Simplification](#expression-simplification)
    + [algApplyRulesSelectively](#algapplyrulesselectively)
    + [algApplyRules](#algapplyrules)
    + [algPartiallySimplify](#algpartiallysimplify)
    + [algSimplify](#algsimplify)
  * [Single Expression Tests](#single-expression-tests)
    + [algValid](#algvalid)
    + [algValued](#algvalued)
    + [algPartiallySimplified](#algpartiallysimplified)
    + [algSimplified](#algsimplified)
  * [Expression Comparison Tests](#expression-comparison-tests)
    + [algIdentical](#algidentical)
    + [algEqual](#algequal)
    + [algPartiallyEquivalent](#algpartiallyequivalent)
    + [algEquivalent](#algequivalent)


## Algebra Language

The algebra grammar accepts expressions that cover the needs of middle-school algebra and more. An algebra expression consists of operands connected by usual math operators. Parentheses can also be used to group subexpressions together.

- The grammar supports the following operands:
  * Variables as single letters, upper or lower case (e.g., `x`, `y`, `z`)
  * Numbers in one of the following formats:
    + Decimal integers, as a sequence of digits optionally preceded by a sign (`1234`, `-5678`)
    + Real decimal numbers, as a sequence of digits including a decimal dot, and optionally preceded by a sign (`3.456`, `-0.678`)
    + Real decimal numbers in scientific notation, as a real or integer number followed by the character `E` or `e` and by an (optionally signed) integer representing the 10-based exponent (`1.234E+10`, `-0.056e-5`)
    + Integers in bases 2, 8, or 16, as a `0` followed by a `B` or `b` for binary, `O` or `o` for octal, `X` or `x` for hexadecimal, and by a sequence of digits in the corresponding base (`0B010001101`, `0o1234567`, `0X1234abc`)
  * Symbolic constants (e.g., `pi`, `E`)
  * Unknown (`?`)
- The grammar supports the following operators, with their representations, in precedence order from highest to lowest:
  * Paretheses:
    + _LPAREN_: left parenthesis, unary operator: `(`
    + _RPAREN_: right parenthesis, unary operator: `)`
  * Power operators:
    + _EXP_: exponentiation, binary operator: `^`, `**`
    + _SQRT_: square root, unary operator: `|`, `√`
  * Unary sign operators:
    + _UPLUS_: positive sign, unary operator: `+`
    + _UMINUS_: negative sign, unary operator: `-`
  * Multiplication operators:
    + _TIMES_: multiplication, binary operator: `*`, `×`, `·`
    + _DIVIDE_: division, binary operator: `/`, `÷`
    + _ITIMES_: implicit multiplication, binary operator: ` ` (empty operator)
    + _IDIVIDE_: integer division, binary operator: `//`
    + _REM_: remainder, binary operator: `%`
  * Addition operators:
    + _PLUS_: addition, binary operator: `+`
    + _MINUS_: subtraction, binary operator: `-`
  * Relational operators:
    + _LESS_: less than, binary operator: `<`
    + _LESSEQUAL_: less than or equal to, binary operator: `<=`, `≤`
    + _GREATER_: greater than, binary operator: `>`
    + _GREATEREQUAL_: greater than or equal to, binary operator: `>=`, `≥`
    + _EQUAL_: equal to, binary operator: `=`, `==`
    + _NOTEQUAL_: not equal to, binary operator: `!=`, `/=`, `<>`, `≠`

For generated expressions, the grammar will use the first symbol in each group by default.

__Examples of algebra expressions__

```
2x^2 + 3x - 5
7x > 5y
2x + |3 = 5
```

### Operator precedence and associativity

The grammar applies the following precedence and associativity to the accepted operators, where lower numbers mean greater precedence.

| Operator     | Precedence | Associativity |
| ------------ | ---------- | ------------- |
| EXP          | 1          | right         |
| SQRT         | 1          | right         |
| UPLUS        | 2          | none          |
| UMINUS       | 2          | none          |
| TIMES        | 3          | left          |
| DIVIDE       | 3          | left          |
| IDIVIDE      | 3          | left          |
| REM          | 3          | left          |
| PLUS         | 4          | left          |
| MINUS        | 4          | left          |
| LESS         | 5          | none          |
| LESSEQUAL    | 5          | none          |
| GREATER      | 5          | none          |
| GREATEREQUAL | 5          | none          |
| EQUAL        | 5          | none          |
| NOTEQUAL     | 5          | none          |


## Transformation Rules

Some of the functions below take one or a list of transformation rules, and they apply those rules to expressions given as arguments. Transformations are also useful in expression simplification. These rules correspond to algebra axioms or theorems. Here's a list of the rules that can be applied to expressions. The transformation formulas below are considered formula schemas, in that the variables can be consistently substituted with any other expressions.

### flatten
- __Description:__ Flatten an expression by removing redundant parentheses and converting negation and division to addition and multiplication respectively.
- __Formulas:__  
  `a + (b + c)` => `a + b + c`  
  `a - (b + c)` => `a - b - c`  
  `a * (b * c)` => `a * b * c`  
  `a / (b * c)` => `a / b / c`

### removeIdentity
- __Description:__ Remove identity elements from an expression.
- __Formulas:__  
  `a + 0` => `a`  
  `a - 0` => `a`  
  `a * 1` => `a`  
  `a / 1` => `a`  
  `a^0` => `1`  
  `a^1` => `a`

### computeConstants
- __Description:__ Compute the value of constant expressions.
- __Formulas:__  
  `a + b` => `c` if a and b are constants and c is the sum of a and b  
  `a - b` => `c` if a and b are constants and c is the difference of a and b  
  `a * b` => `c` if a and b are constants and c is the product of a and b  
  `a / b` => `c` if a and b are constants and c is the quotient of a and b  
  `a^b` => `c` if a and b are constants and c is the power of a to b

### combineSimilar
- __Description:__ Combine terms that have same variables.
- __Formulas:__  
  `ax + bx` => `cx` if a and b are constants and c is the sum of a and b  
  `a^x * b^x` => `c^x` if a and b are constants and c is the product of a and b

### expand
- __Description:__ Expand an expression by applying the distributive property.
- __Formulas:__  
  `(a + b)^c` => `(a + b)(a + b)^(c - 1)` if c is an integer greater than 1  

### distribute
- __Description:__ Apply the distributive property to an expression.
- __Formulas:__  
  `a * (b + c)` => `a * b + a * c`  
  `(a + b) * (c + d)` => `a * c + a * d + b * c + b * d`  
  `a^(b + c)` => `a^b * a^c`  
  `(a * b)^c` => `a^c * b^c`


## Functions

Functions in this module are used to manipulate algebra expressions. They can be used in matching formulas to determine whether a student's input is correct.

Expressions are passed to functions either as parse trees or as strings. The functions return values of both types, depending on what kind of expressions they received as arguments.

Some functions take a list of transformation rules, and they apply those rules to expressions given as arguments. Transformations are also useful in expression simplification.

Some functions take a _bindings_ argument. It should be either a generic object whose properties are the variable names, or an object that implements a `get` method, taking a variable name as an argument. The bindings are used to evaluate expressions that contain variables. If the _bindings_ argument is not given, the function uses values from the tutor's variable table.

Some functions can take options that control how the function behaves. The options are passed as an object with key-value pairs. The keys are the option names, and the values are the option values.

When functions run into errors, they return `null`.

### Function Index

- [Basic Functions](#basic-functions)
  * [algParse](#algparse)
  * [algGetError](#alggeterror)
  * [algStringify](#algstringify)
  * [algEvaluate](#algevaluate)
  * [algSort](#algsort)
- [Expression Inspection](#expression-inspection)
  * [algGetOperator](#alggetoperator)
  * [algGetOperators](#alggetoperators)
  * [algGetVariables](#alggetvariables)
  * [algGetOperands](#alggetoperands)
  * [algGetExpression](#alggetexpression)
- [Expression Transformations](#expression-transformations)
  * [algFindExpression](#algfindexpression)
  * [algCreateExpression](#algcreateexpression)
  * [algReplaceExpression](#algreplaceexpression)
  * [algDeleteExpression](#algdeleteexpression)
- [Expression Manipulation](#expression-manipulation)
  * [algApplyRulesSelectively](#algapplyrulesselectively)
  * [algApplyRules](#algapplyrules)
  * [algPartiallySimplify](#algpartiallysimplify)
  * [algSimplify](#algsimplify)
- [Single Expression Tests](#single-expression-tests)
  * [algValid](#algvalid)
  * [algValued](#algvalued)
  * [algPartiallySimplified](#algpartiallysimplified)
  * [algSimplified](#algsimplified)
- [Expression Comparison Tests](#expression-comparison-tests)
  * [algIdentical](#algidentical)
  * [algEqual](#algequal)
  * [algPartiallyEquivalent](#algpartiallyequivalent)
  * [algEquivalent](#algequivalent)

## Basic Functions

These functions perform basic operations on expressions, like parsing, generating strings, sorting, evaluating, etc.

- [algParse](#algparse)
- [algGetError](#alggeterror)
- [algStringify](#algstringify)
- [algEvaluate](#algevaluate)
- [algSort](#algsort)

### algParse

__algParse__(_expression_, {_order = false_, _removeParentheses = false_})

- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to parse, as a string or a tree
  * _order:_ `<Boolean>` - an option boolean indicating whether the result be sorted
  * _removeParentheses:_ `<Boolean>` - an option boolean indicating whether to remove unnecessary parentheses
- __Result:__ `<Tree>` a parse tree representing the given expression
- __Description:__ Parses the given expression and returns the parse tree. If the expression cannot be parsed, it returns `null`. If the expression is already a parse tree  a deep copy of it is returned. If _order_ is `true`, the result is sorted structurally, moving more complex subexpressions towards the end of the expression. If _removeParentheses_ is `true`, unnecessary parentheses are removed from the result.
- __Usage Examples:__

  ```js
  algParse("2x + x - 3 + 5")
  ```
  => a parse tree representing the expression

### algGetError

__algGetError__(_expression_)

- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to parse, as a string or a tree
- __Result:__ `<Object>` - an error object describing a parse error generated while parsing the given expression
- __Description:__ Parses the given expression and returns `null` if successful. If the expression cannot be parsed, it returns the error object generated during the parse. The error object contains two properties: a `message` string and a `hash` of additional information. If the expression is already a parse tree it also returns `null`.
- __Usage Examples:__

  ```js
  algGetError("2(x + 1x - 3) + 2 * / 5")
  ```
  => an error object describing the parse error

### algStringify

__algStringify__(_expression_)

- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to stringify, as a string or a tree
- __Result:__ `<String>` - an algebra expression string representing the given expression
- __Description:__ Generates an algebra expression string representing the same expression as the input parse tree. If the input expression is a string it is returned unchanged.
- __Usage Examples:__

  ```js
  algStringify(tree)
  ```
  => `2(x + 1x - 3) + 2 * 5` if `tree` is the tree generated from the same expression by `algParse`

### algEvaluate

__algEvaluate__(_expression_, _bindings = null_)
- __Arguments:__
    * _expression:_ `<String|Tree>` - an algebra expression to evaluate
    * _bindings:_ `<Object|null>` - an option object representing the variable bindings to use in the evaluation
- __Returns:__ `<Number>` - result of evaluating the expression
- __Description:__ Attempt to evaluate an expression given the variable table and BRD-specific settings. The _bindings_ object, if given, should be either a generic object whose properties are the variable names, or an object that implements a `get` method, taking a variable name as an argument. Missing variables are considered unknown, in which case the function returns `false`. If _bindings_ is given, the function will use the values specified in it; otherwise it uses values from the tutor's variable table. If the expression contains variables that don't have a value in either place, it returns `NaN`. If the expression is already a parse tree, the function evaluates it directly. If the expression is a string, it parses it first and then evaluates the resulting parse tree.
  __Usage Examples:__

  ```js
  algEvaluate("4x + 9")
  ```
  => `41`if x=8 in the variable table.

  ```js
  algEvaluate("4x + 9", {x: 4})
  ```
  => `25`

### algSort

__algSort__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to sort, as a string or a tree
- __Result:__ `<String|Tree>` - an algebra expression as a string or a tree, representing the sorted expression
- __Description:__ Returns the expression sorted structurally. The sorting moves more complex subexpressions towards the end of the expression.
- __Usage Examples:__

  ```js
  algSort("x + 2x - 3 + 5")
  ```
  => `"2x + x + 5 - 3"`

  ```js
  algSort("5 * 2 + (x + x + (-3)) * 2")
  ```
  => `"2(x + x + (-3)) + 5 * 2"`

## Expression Inspection

These functions search a given expression for generic types of elements and return the elements found.

- [algGetOperator](#alggetoperator)
- [algGetOperators](#alggetoperators)
- [algGetVariables](#alggetvariables)
- [algGetOperands](#alggetoperands)
- [algGetExpression](#alggetexpression)

### algGetOperator

__algGetOperator__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to search, as a string or a tree
- __Result:__ `<String>` - an operator strings representing the main operator in the expression
- __Description:__ Returns the main (top level in parse tree) operator of the given expression. If the expression is given as a string it is parsed first.
- __Usage Examples:__

  ```js
  algGetOperator("5 * 2 + (x + x + (-3)) * 2")
  ```
  => `"PLUS"`

  ```js
  algGetOperator("(x * y)^3")
  ```
  => `"EXP"`

### algGetOperators

__algGetOperators__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to search, as a string or a tree
- __Result:__ `<Array<String>>` - an array of operator strings representing all operators in the expression
- __Description:__ Returns the array of operators in the given expression. If the expression is given as a string it is parsed first. The list is sorted by the order of the operators in the expression (inorder tree traversal) and can contain duplicates.
- __Usage Examples:__

  ```js
  algGetOperators("5 * 2 + (x + x + (-3)) * 2")
  ```
  => `["TIMES", "PLUS", "PLUS", "PLUS", "UMINUS", "TIMES"]`

  ```js
  algGetOperators("(x * y)^3")
  ```
  => `["TIMES", "EXP"]`

### algGetVariables

__algGetVariables__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to search, as a string or a tree
- __Result:__ `<Array<String>>` - an array of strings representing all variables in the expression
- __Description:__ Returns the list (as a Javascript array) of variables names in the given expression. The list is sorted by the order of the variables in the expression (inorder tree traversal) and can contain duplicates.
- __Usage Examples:__

  ```js
  algGetVariables("2(x + 1x - 3) + 2 * / 5")
  ```
  => `["x", "x"]`

  ```js
  algGetVariables("(x * y)^3")
  ```
  => `["x", "y"]`

### algGetOperands

__algGetOperands__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to search, as a string or a tree
- __Result:__ `<Array<String|Tree>>` - an array of subexpressions as strings or trees, representing the operands for the main expression operator
- __Description:__ Returns the list (as a Javascript array) of operands for the main operator in the given expression. The components of the list are either strings or parse trees, depending on the type of the given expression. The list is sorted in the order the operands occur in the expression.
- __Usage Examples:__

  ```js
  algGetOperands("5 * 2 + (x + x + (-3)) * 2")
  ```
  => `["5 * 2", "(x + x + (-3)) * 2"]`

  ```js
  algGetOperands("(x * y)^3")
  ```
  => `["(x * y)", "3"]`

### algGetExpression

__algGetExpression__(_expression_, _{start = 0, end = Infinity}_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to search, as a string or a tree
  * _start:_ `<Integer>` - an option integer representing the start index in the expression string (defaulting to 0)
  * _end:_ `<Integer>` - an option integer representing the end index in the expression string (defaulting to the end of the expression)
- __Result:__ `<String|Tree>` - a subexpression as string or tree, representing the expression between the given indices
- __Description:__ Returns a subexpression that represents the expression between the given indices of the whole expression string. It only works on expressions that result from parsing a string, without any other manipulations. The indices need to spread a proper subexpression, otherwise the result is `null` (but extra spaces around the subexpression are acceptable).
- __Usage Examples:__

  ```js
  algGetExpression("5 * 2 + (x + x + (-3)) * 2")
  ```
  => `"5 * 2 + (x + x + (-3)) * 2"`

  <!-- ```js
  algGetExpression("5 * 2 + (x + x + (-3)) * 2", {start: 5})
  ```
  => `"¬Q ∨ (R ∧ S)"`

  ```js
  algGetExpression("(¬P ∧ Q) ∨ (¬Q ∧ R)", {start: 10, end: 19})
  ```
  => `"¬Q ∧ R"`

  ```js
  algGetExpression("¬R ∧ Q ∧ ¬P", {start: 0, end: 6})
  ```
  => `"¬R ∧ Q"`

  ```js
  algGetExpression("¬R ∧ Q ∧ ¬P", {start: 5, end: 7})
  ```
  => `"Q"`

  ```js
  algGetExpression("¬R ∧ Q ∧ ¬P", {start: 5, end: 9})
  ```
  => `null` -->

## Expression Manipulations

These functions perform specific transformations on given expressions.

- [algFindExpression](#algfindexpression)
- [algCreateExpression](#algcreateexpression)
- [algReplaceExpression](#algreplaceexpression)
- [algDeleteExpression](#algdeleteexpression)

### algFindExpression

__algFindExpression__(_expression_, _subexpression_, {_paths = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to search, as a string or a tree
  * _subexpression:_ `<String|Tree>` - an algebra subexpression to search for, as a string or a tree
  * _paths:_ `<Boolean>` - an option boolean indicating whether to return location information in the result
- __Result:__ `<Array<String|Tree>>` - an array of expressions as strings or trees, representing subexpressions equal to the given subexpression
- __Description:__ Returns a list of subexpressions of the given expression (including possibly the whole expression) that are equal to the given subexpression. The test is done at the parse tree level, not at the string level. The list is sorted by the order of the subexpression operators in the expression (inorder tree traversal).
If _paths_ is set to `true`, the result will include location information in the form of paths that can be used subsequently in transformation operations. If the results are strings, they will be boxed in objects of String type, so path information can be attached.
- __Usage Examples:__

  ```js
  algFindExpression("5 * 2 + (x + x + (-3)) * 2", "5 * 2")
  ```
  => `["5 * 2"]`

  ```js
  algFindExpression("5 * 2 + (x + x + (-3)) * 2", "x", {paths: true})
  ```
  => `["x", "x"] {path: ...}`

### algCreateExpression

__algCreateExpression__(_operator_, _expression_, _expressions..._)
- __Arguments:__
  * _operator:_ `<String>` - an operator string to use in new expression
  * _expression_: `<String|Tree>` - an algebra expression, as a string or a tree
  * _expressions...:_ `<String|Tree>...` - a sequence of one or more algebra expressions, each as a string or a tree
- __Result:__ `<String|Tree>` - a new algebra expression as a string or tree, representing the result of creating a new expression with the given operator and operands
- __Description:__ Returns a new expression created by using the given _operator_ as the main operator, the given _expression_ as the first or only operand, and the other given _expressions..._ as the rest of the operands. Returns `null` if not enough operands are provided. Ignores any extra operands (but "PLUS" and "MINUS" operators can take any number of operands higher or equal than 2). The _operator_ is one of the string names in the list of operators listed in [Algebra Language](#algebra-language).
- __Usage Examples:__

  ```js
  algCreateExpression("PLUS", "5 * 2", "(x + x + (-3)) * 2")
  ```
  => `"5 * 2 + (x + x + (-3)) * 2"`

  ```js
  algCreateExpression("EXP", "(x * y)", "3")
  ```
  => `"(x * y) ^ 3"`

### algReplaceExpression

__algReplaceExpression__(_expression_, _oldsubexpression_, _newsubexpression_, _locator = null_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to change, as a string or a tree
  * _oldsubexpression:_ `<String|Tree>` - an algebra subexpression to replace, as a string or a tree
  * _newsubexpression:_ `<String|Tree>` - an algebra subexpression to replace with, as a string or a tree
  * _locator:_ `<Array|Number|String>` - an option object representing the old subexpression location
- __Result:__ `<String|Tree>` - an expression as a string or tree, representing the result of the replacement
- __Description:__ Returns a new expression that is the result of replacing the _oldsubexpression_ with the _newsubexpression_ in the given _expression_. The _locator_ parameter can be an object used to select among multiple occurrences of the given _oldsubexpression_. It can be a path array, an index number, or a string representing the path of the _subexpression_ in the whole _expression_'s parse tree. If the _location_ parameter is missing and _oldsubexpression_ is obtained through a previous _algFindExpression_ call with a _paths_ option of `true`, it already contains location information allowing for its efficient retrieval within _expression_. If _subexpression_ does not include location information and _location_ is undefined, the function will replace the first occurrence of the _oldsubexpression_ with _newsubexpression_.
- __Usage Examples:__

  ```js
  algReplaceExpression("(x * x) ^ 3", "x", "z")
  ```
  => `"(z * x) ^ 3"`

  ```js
  algReplaceExpression("(x * x) ^ 3", "x", "z", ["base"])
  ```
  => `"z ^ 3"`

  ```js
  algReplaceExpression("(x * x) ^ 3", "x", "z", ["exp"])
  ```
  => `null`

### algDeleteExpression

__algDeleteExpression__(_expression_, _subexpression_, _locator = null_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to change, as a string or a tree
  * _subexpression:_ `<String|Tree>` - an algebra subexpression to delete, as a string or a tree
  * _locator:_ ``<Array|Number|String>` - an option object representing the old subexpression location
- __Result:__ `<String|Tree>` - an expression as a string or tree, representing the result of the deletion
- __Description:__ Returns a new expression that is the result of deleting the _subexpression_, together with its corresponding operators, from the given _expression_. The _locator_ parameter can be an object used to select among multiple occurrences of the given _oldsubexpression_. It can be a path array, an index number, or a string representing the path of the _subexpression_ in the whole _expression_'s parse tree. If the _locator_ parameter is missing and _subexpression_ is obtained through a previous _algFindExpression_ call with a _paths_ option of `true`, it already contains location information allowing for its efficient retrieval within _expression_.  If _subexpression_ does not include location information and _location_ is undefined, the function will delete the first occurrence of the _subexpression_ in _expression_.
- __Usage Examples:__

  ```js
  algDeleteExpression("(x * x) ^ 3", "x")
  ```
  => `"x ^ 3"`

  ```js
  algDeleteExpression("(x * x) ^ 3", "x", ["base"])
  ```
  => `"3"`

  ```js
  algDeleteExpression("(x * x) ^ 3", "x", ["exp"])
  ```
  => `null`

## Expression Simplification

- [algApplyRulesSelectively](#algapplyrulesselectively)
- [algApplyRules](#algapplyrules)
- [algPartiallySimplify](#algpartiallysimplify)
- [algSimplify](#algsimplify)

### algApplyRulesSelectively

__algApplyRulesSelectively__(_expression_, _rules_, {_global = true_, _index = null, _indices = []_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to transform, as a string or a tree
  * _rules:_ `<String|Array>` - a rule name string or an array of rule names to apply
  * _global_:_ `<Boolean>` - an option boolean indicating application scope
  * _index:_ `<Integer>` - an option integer representing the position of the result of the rules application
  * _indices:_ `<Array<Integer>>` - an option array of integers representing the subset of operands to which the rules should be applied
- __Result:__ `<String|Tree>` - an expression as a string or tree, representing the result of applying the given rules to one or more subexpressions in the given expression
- __Description:__ Returns an expression that is the result of applying the rules in the given second argument to subexpression of the first argument specified by the rest of the arguments. This function is useful for expressions with an additive or multiplicative operator, which could have multiple operands. On other expressions it performs the same change as [algApplyRules](#algapplyrules). If _index_ is present, it selects the first operand to apply the rule to, which is also the place of the result if some of the rules results in combining multiple operands. If _indices_ is present, it selects the rest subset  of operands to apply the rules to. If both _index_ and _indices_ are missing, the rules are applied to all operands. _global_ indicates whether the rules are applied to the whole expression or rather only to the main operator in the expression. So if it is missing, the rules are applied to the whole expression. If _rules_ is missing or empty, it returns the expression unchanged.
- __Usage Examples:__

  ```js
  algApplyRulesSelectively("2(1x + 1x - 3) + 2 * 5", ["removeIdentity"], 0)
  ```
  => `"2(x + x - 3) + 2 * 5"`

  ```js
  algApplyRulesSelectively("2(1x + 1x - 3) + 2 * 5", ["removeIdentity"], 1)
  ```
  => `"2(1x + 1x - 3) + 2 * 5"`

  ```js
  algApplyRulesSelectively("1x + 1x - 3", ["removeIdentity"], 1)
  ```
  => `"1x + x - 3"`

  ```js
  algApplyRulesSelectively("1x + 1x - 3", ["removeIdentity"], 0, [1])
  ```
  => `"x + x - 3"`

  ```js
  algApplyRulesSelectively("2(x + 1x - 3) + 2 * 5", ["combineSimilar"], 0)
  ```
  => `"2(2x - 3) + 2 * 5"`

### algApplyRules

__algApplyRules__(_expression_, _rules_, {_global = true_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to transform, as a string or a tree
  * _rules:_ `<String|Array>` - a rule name string or an array of rule names to apply
  * _global:_ `<Boolean>` - an option boolean indicating application scope
- __Result:__ `<String|Tree>` - an expression as a string or tree, representing the result of applying the given rules to the given expression
- __Description:__ Returns an expression that is the result of applying the rule or rules in the given second argument to the expression in the first argument. _global_ indicates whether the rules are applied to the whole expression or rather only to the main operator in the expression. So if it is missing, the rules are applied to the whole expression. If _rules_ is missing or empty, it returns the expression unchanged.
- __Usage Examples:__

  ```js
  algApplyRules("a / (b * c)", ["flatten"])
  ```
  => `"a / b / c"`

  ```js
  algApplyRules("2(x + 1x - 3) + 2 * 5", ["removeIdentity"])
  ```
  => `"2(x + x - 3) + 2 * 5"`

  ```js
  algApplyRules("2(x + 1x - 3) + 2 * 5", ["combineSimilar"])
  ```
  => `"2(2x - 3) + 10"`

### algPartiallySimplify

__algPartiallySimplify__(_expression_, {_order = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to simplify, as a string or a tree
  * _order:_ `<Boolean>` - an option boolean indicating whether the result be sorted
- __Result:__ `<String|Tree>` - a partially simplified expression equivalent to the given expression, as a string or tree
- __Description:__ Returns an expression that represents the given expression simplified by applying the transformation rules of `flatten` and `removeIdentity`. If _order_ is `true`, the result will be sorted structurally, moving more complex subexpressions towards the start of the expression.
- __Usage Examples:__

  ```js
  algPartiallySimplify("2 * 5 + 2(x + (1x - 3))")
  ```
  => `"2 * 5 + 2(x + x - 3)"`

  ```js
  algPartiallySimplify("2 * 5 + 2(x + (1x - 3))", {order: true})
  ```
  => `"2(x + x - 3) + 2 * 5"`

### algSimplify

__algSimplify__(_expression_, {_order = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to simplify, as a string or a tree
  * _order:_ `<Boolean>` - an option boolean indicating whether the result be sorted
- __Result:__ `<String|Tree>` - a simplified expression equivalent to the given expression, as a string or tree
- __Description:__ Returns an expression that represents the given expression simplified by applying all transformation rules. If _order_ is `true`, the result will be sorted structurally, moving more complex subexpressions towards the start of the expression.
- __Usage Examples:__

  ```js
  algSimplify("2 * 5 + 2(x + (1x - 3))")
  ```
  => `"4 + 4x"`

  ```js
  algSimplify("2 * 5 + 2(x + (1x - 3))", {order: true})
  ```
  => `"4x + 4"`

## Single Expression Tests

These functions perform basic tests corresponding to some of the functions in previous sections, that is they test whether the given expression would return a valid result or the same result when one of the functions is called on it.

- [algValid](#algvalid)
- [algValued](#algvalued)
- [algPartiallySimplified](#algpartiallysimplified)
- [algSimplified](#algsimplified)

### algValid

__algValid__(_expression_, {_ordered = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to test, as a string or a tree
  * _ordered:_ `<Boolean>` - an option boolean indicating whether the expression is sorted
- __Result:__ `<Boolean>` - a boolean value indication whether the given expression is valid or not
- __Description:__ Returns a boolean value that indicates whether the given expression is valid or not. Expression validity is checked by attempting to parse it. It corresponds to function [algParse](#algparse). If _ordered_ is `true`, the function also checks whether the expression is sorted structurally, moving more complex subexpressions towards the start of the expression. It corresponds to function [algSort](#algsort).
- __Usage Examples:__

  ```js
  algValid("3y + 2x + 4")
  ```
  => `true`

  ```js
  algValid("3y * / 2x + 4")
  ```
  => `false`

### algValued

__algValued__(_expression_, _bindings = null_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to test, as a string or a tree
  * _bindings:_ `<Object|null>` - an optional object representing a list of variable bindings
- __Result:__ `<Boolean>` - a boolean value indicating whether the given expression has a value or is unknown
- __Description:__ Returns a boolean value that indicates whether the given expression can be evaluated to number or not (because some variables might not have a value). The test is performed by attempting to evaluate the expression using function `algEvaluate`. The _bindings_ object, if given, should be either a generic object whose properties are the variable names, or an object that implements a `get` method, taking a variable name as an argument. Variables in the expression are evaluated against their values in the _bindings_ object, if present, otherwise in the tutor's variable table. Missing variables are considered unknown, in which case the function returns `false`. It corresponds to function [algEvaluate](#algevaluate).
- __Usage Examples:__

  ```js
  algValued("4x + 9")
  ```
  => `true`if x has a value in the variable table, `false` otherwise

  ```js
  algValued("4x + 9", {x: 4})
  ```
  => `true`

### algPartiallySimplified

__algpartiallySimplified__(_expression_, {_ordered = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to test, as a string or a tree
  * _ordered:_ `<Boolean>` - an option boolean indicating whether order should matter for the test
- __Result:__ `<Boolean>` - a boolean value indicating if the given expression is partially simplified
- __Description:__ Returns a boolean value that indicates whether the given expression is partially simplified. The test is done by applying the `algPartiallySimplify` function to the given expression, and comparing the result against the original parsed expression. It corresponds to function [algPartiallySimplify](#algpartiallysimplify).
- __Usage Examples:__

  ```js
  algPartiallySimplified("2 * 5 + 2(x + (1x - 3))")
  ```
  => `false`

  ```js
  algPartiallySimplified("2 * 5 + 2(x + x - 3)")
  ```
  => `true`

### algSimplified

__algSimplified__(_expression_, {_ordered = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - an algebra expression to test, as a string or a tree
  * _ordered:_ `<Boolean>` - an option boolean indicating whether order should matter for the test
- __Result:__ `<Boolean>` - a boolean value indicating if the given expression is simplified
- __Description:__ Returns a boolean value that indicates whether the given expression is fully simplified. The test is done by applying the `algSimplify` function to the given expression, and comparing the result against the original parsed expression. It corresponds to function [algSimplify](#algsimplify).
- __Usage Examples:__

  ```js
  algSimplified("2 * 5 + 2(x + x - 3)")
  ```
  => `false`

  ```js
  algSimplified("4 + 4x")
  ```
  => `true`

  ```js
  algSimplified("4 + 4x", {ordered: true})
  ```
  => `false`

  ```js
  algSimplified("4x + 4", {ordered: true})
  ```
  => `true`

## Expression Comparison Tests

These functions perform comparison tests on two given expressions to determine if they are 'equivalent' from a specific point of view. They mostly work by applying one of the previous functions on the two expressions and comparing the results.

- [algIdentical](#algidentical)
- [algEqual](#algequal)
- [algPartiallyEquivalent](#algpartiallyequivalent)
- [algEquivalent](#algequivalent)

### algIdentical

__algIdentical__(_expression1_, _expression2_, {_sameOrder = false_, _ignoreParentheses = false_})
- __Arguments:__
  * _expression1:_ `<String|Tree>` - an algebra expression to compare, as a string or a tree
  * _expression2:_ `<String|Tree>` - an algebra expression to compare, as a string or a tree
  * _sameOrder:_ `<Boolean>` - an option boolean indicating whether order should matter for the test
  * _ignoreParentheses:_ `<Boolean>` - an option boolean indicating whether parentheses should be ignored for the test
- __Result:__ `<Boolean>` - a boolean value indicating whether the given expressions are identical
- __Description:__ Returns a boolean value that indicates whether the two given expressions are identical. Identity is tested by parsing and sorting the two expressions and comparing the results, so two expressions ordered differently are still considered identical. If _sameOrder_ is true, the expressions must also be ordered the same way, so they are not sorted before being compared. It uses the function `algSort` for sorting. If _ignoreParentheses_ is true, the expressions are compared ignoring parentheses.
- __Usage Examples:__

  ```js
  algIdentical("2 * 5 + 2(x + x - 3)", "2(x + x - 3) + 2 * 5")
  ```
  => `true`

  ```js
  algIdentical("2 * 5 + 2(x + x - 3)", "2(x + x - 3) + 2 * 5", {sameOrder: true})
  ```
  => `false`

  ```js
  algIdentical("2 * 5 + 2(x + x - 3)", "2(x + (x - 3)) + 2 * 5")
  ```
  => `false`

  ```js
  algIdentical("2 * 5 + 2(x + x - 3)", "2(x + (x - 3)) + 2 * 5", {ignoreParentheses: true})
  ```
  => `true`

### algEqual

__algEqual__(_expression1_, _expression2_, _bindings = null_)
- __Arguments:__
  * _expression1:_ `<String|Tree>` - an algebra expression to compare, as a string or a tree
  * _expression2:_ `<String|Tree>` - an algebra expression to compare, as a string or a tree
  * _bindings:_ `<Object|null>` - an optional object representing a list of variable bindings
- __Result:__ `<Boolean>` - a boolean value indicating whether the given expressions have the same value
- __Description:__ Returns a boolean value that indicates whether the two given expressions evaluate to the same numeric value. The test is performed by evaluating the two expressions using function `algEvaluate`, and comparing the results. Variables in the expression are evaluated against their values in the _bindings_ object, if present, otherwise in the tutor's variable table. The _bindings_ object should be either a generic object whose properties are the variable names, or an object that implements a `get` method, taking a variable name as an argument. If one of the expressions cannot be evaluated to a number, the function returns `false`.
- __Usage Examples:__

  ```js
  algEqual("4x + 9", "3x + 14")
  ```
  => `true` if x has a value of `5` in the variable table, `false` otherwise

  ```js
  algEqual("4x + 9", "3x + 14", {x: 5})
  ```
  => `true`

  ```js
  algEqual("4x + 9", "3x + 14", {x: 4})
  ```
  => `false`

### algPartiallyEquivalent

__algPartiallyEquivalent__(_expression1_, _expression2_, {_sameOrder = false_})
- __Arguments:__
  * _expression1:_ `<String|Tree>` - an algebra expression to compare, as a string or a tree
  * _expression2:_ `<String|Tree>` - an algebra expression to compare, as a string or a tree
  * _sameOrder:_ `<Boolean>` - an option boolean indicating whether order should matter for the test
- __Result:__ `<Boolean>` - a boolean value indicating whether the given expressions are partially equivalent
- __Description:__ Returns a boolean value that indicates whether the two given expressions are partially equivalent. The test is performed by partially simplifying the two expressions and comparing the results. It uses function `algPartiallySimplify` for simplification. If _sameOrder_ is true, the expressions must also be ordered the same way, so they are not sorted before being compared. It uses the function `algSort` for sorting. It corresponds to function [algPartiallySimplify](#algpartiallysimplify).
- __Usage Examples:__

  The following table shows examples of results for the function call `algPartiallyEquivalent(expression1, expression2)`:
  |  _expression1_       |  _expression2_               | __Result__ |
  |----------------------|------------------------------|------------|
  | 2x + x - 3 + 5       | 2 * x + x + (-3) + 5         | true       |
  | 2x + x - 3 + 5       | x * 2 + 1x + 5 - 3           | true       |
  | 2x + x - 3 + 5       | 3x + 2                       | false      |
  | 2(x + x - 3) + 5 * 2 | 2(x + 1x - 3) + 2 * 5        | true       |
  | 2(x + x - 3) + 5 * 2 | (x + 1x - 3)2 + 2 * 5        | true       |
  | 2(x + x - 3) + 5 * 2 | (x + x * 1 - 3 * 1)2 + 2 * 5 | true       |
  | 2(x + x - 3) + 5 * 2 | 5 * 2 + (x + x + (-3))2      | true       |

  The following table shows examples of results for the function call `algPartiallyEquivalent(expression1, expression2, {sameOrder: true})`:
  |  _expression1_       |  _expression2_               | __Result__ |
  |----------------------|------------------------------|------------|
  | 2x + x - 3 + 5       | 2 * x + x + (-3) + 5         | true       |
  | 2x + x - 3 + 5       | x * 2 + 1x + 5 - 3           | false      |
  | 2x + x - 3 + 5       | 3x + 2                       | false      |
  | 2(x + x - 3) + 5 * 2 | 2(x + 1x - 3) + 2 * 5        | false      |
  | 2(x + x - 3) + 5 * 2 | (x + 1x - 3)2 + 2 * 5        | false      |
  | 2(x + x - 3) + 5 * 2 | (x + x * 1 - 3 * 1)2 + 2 * 5 | false      |
  | 2(x + x - 3) + 5 * 2 | 5 * 2 + (x + x + (-3))2      | false      |

### algEquivalent

__algEquivalent__(_expression1_, _expression2_, {_sameOrder = false_})
- __Arguments:__
    * _expression1:_ - `<String>` An algebraic expression
    * _expression2:_ - `<String>` An algebraic expression
    * _sameOrder:_ - `<Boolean>` Whether to require terms to be in the same order [optional, default is false]
- __Returns:__ `<Boolean>` - a boolean value indicating whether the given expressions are equivalent
- __Description:__ Returns a boolean value that indicates whether the two given expressions are equivalent. The test is performed by simplifying the two expressions and comparing the results. It uses function `algSimplify` for simplification. If _sameOrder_ is true, the expressions must also be ordered the same way, so they are not sorted before being compared. It uses the function `algSort` for sorting. It corresponds to function [algSimplify](#algsimplify).
- __Usage Examples:__

  The following table shows examples of results for the function call `algEquivalent(expression1, expression2)`:
  |  _expression1_       |  _expression2_               | __Result__ |
  |----------------------|------------------------------|------------|
  | 2x + x - 3 + 5       | 2 * x + x + (-3) + 5         | true       |
  | 2x + x - 3 + 5       | x * 2 + 1x + 5 - 3           | true       |
  | 2x + x - 3 + 5       | 3x + 2                       | true       |
  | 2(x + x - 3) + 5 * 2 | 2(x + 1x - 3) + 2 * 5        | true       |
  | 2(x + x - 3) + 5 * 2 | (x + 1x - 3)2 + 2 * 5        | true       |
  | 2(x + x - 3) + 5 * 2 | (x + x * 1 - 3 * 1)2 + 2 * 5 | true       |
  | 2(x + x - 3) + 5 * 2 | 5 * 2 + (x + x + (-3))2      | true       |

  The following table shows examples of results for the function call `algEquivalent(expression1, expression2, {sameOrder: true})`:
  |  _expression1_       |  _expression2_               | __Result__ |
  |----------------------|------------------------------|------------|
  | 2x + x - 3 + 5       | 2 * x + x + (-3) + 5         | true       |
  | 2x + x - 3 + 5       | x * 2 + 1x + 5 - 3           | true       |
  | 2x + x - 3 + 5       | 3x + 2                       | true       |
  | 2(x + x - 3) + 5 * 2 | 2(x + 1x - 3) + 2 * 5        | true       |
  | 2(x + x - 3) + 5 * 2 | (x + 1x - 3)2 + 2 * 5        | true       |
  | 2(x + x - 3) + 5 * 2 | (x + x * 1 - 3 * 1)2 + 2 * 5 | true       |
  | 2(x + x - 3) + 5 * 2 | 5 * 2 + (x + x + (-3))2      | false      |

[[Back to top|Algebra Expressions]]

__[[Next >> Logic Expressions|Logic Expressions]]__
