CTAT comes with a module that allows manipulation of algebra expressions. The module consists of a grammar and a library of functions for parsing, generating, searching, testing, comparing, and performing transformations on algebra expressions.

## Index


## Algebra Language

The algebra expressions accepted by the grammar consist of a set of operands connected with algebra operators. Parentheses can be used to group operands and operators. 

- The grammar supports the following operands:
  * Variables as single letters, upper or lower case (e.g., `x`, `y`, `z`)
  * Numbers as decimals (e.g., `1`, `2.5`, `-3`, `4e+10`), binary (e.g. `0b101`), octal (e.g., `0o77`), or hexadecimal (e.g., `0xFF`)
  * Constants (e.g., `pi`, `E`)
  * Unknown (`?`)
- The grammar supports the following operators, with their representations, in precedence order from highest to lowest:
  * _LPAREN_: left parenthesis, unary operator: `(`
  * _RPAREN_: right parenthesis, unary operator: `)`
  * _EXP_: exponentiation, binary operator: `^`, `**`
  * _SQRT_: square root, unary operator: `|`, `√`
  * _UPLUS_: positive sign, unary operator: `+`
  * _UMINUS_: negative sign, unary operator: `-`
  * _TIMES_: multiplication, binary operator: `*`, `×`, `·`, ` ` (empty operator)
  * _DIVIDE_: division, binary operator: `/`, `÷`
  * _IDIVIDE_: integer division, binary operator: `//`
  * _REM_: remainder, binary operator: `%`
  * _PLUS_: addition, binary operator: `+`
  * _MINUS_: subtraction, binary operator: `-`
  * _LESS_: less than, binary operator: `<`
  * _LESSEQUAL_: less than or equal to, binary operator: `<=`, `≤`
  * _GREATER_: greater than, binary operator: `>`
  * _GREATEREQUAL_: greater than or equal to, binary operator: `>=`, `≥`
  * _EQUAL_: equal to, binary operator: `=`, `==`
  * _NOTEQUAL_: not equal to, binary operator: `!=`, `/=`, `<>`, `≠`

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
| CURT         | 1          | right         |
| UPLUS        | 2          | none          |
| UMINUS.      | 2          | none          |
| TIMES        | 4          | left          |
| DIVIDE.      | 4          | left          |
| IDIVIDE      | 4          | left          |
| REM          | 4          | left          |
| PLUS         | 5          | left          |
| MINUS        | 6          | left          |
| LESS         | 7          | none          |
| LESSEQUAL    | 8          | none          |
| GREATER      | 9          | none          |
| GREATEREQUAL | 9          | none          |
| EQUAL        | 10         | none          |
| NOTEQUAL     | 10         | none          |


## Transformation Rules

Some of the functions below take one or a list of transformation rules, and they apply those rules to expressions given as arguments. Transformations are also useful in expression simplification. These rules correspond to algebra axioms or theorems. Here's a list of the rules that can be applied to expressions. The transformation formulas below are considered formula schemas, in that the variables can be consistently substituted with any other expressions.

### flatten
- __Description:__ Flatten an expression by removing redundant parentheses and converting negation and division to addition and multiplication respectively.
- __Formulas:__  
  `a + (b + c)` => `a + b + c`  
  `a - (b + c)` => `a + -b + -c`  
  `a * (b * c)` => `a * b * c`  
  `a / (b * c)` => `a * 1/b * 1/c`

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

[//]: # Some functions take a variable table, which is a mapping of variable names to values. The variable table is used to evaluate expressions that contain variables.

[//]: # Some functions take a list of variable names, which is used to determine which variables are considered "free" in an expression. Free variables are those that are not bound by a quantifier or a function.

Some functions can take options that control how the function behaves. The options are passed as an object with key-value pairs. The keys are the option names, and the values are the option values.

When functions run into errors, they return `null`.

### algEquivalent

__algEquivalent__(_expression1_, _expression2_[, _sameOrder_])
- __Arguments:__
    * _expression1_ - `<String>` An algebraic expression
    * _expression2_ - `<String>` An algebraic expression
    * _sameOrder_ - `<Boolean>` Whether to require terms to be in the same order [optional, default is false]
- __Returns:__ `<Boolean>` - TRUE or FALSE
- __Description:__ Determine whether 2 algebraic expressions are equivalent when fully simplified. 
  __Usage Examples:__

``` wiki
algEquiv(input, "4x+9")
```
returns true if the student input is "9 + 4x" or "9+2x+2x"

More examples of behavior, where == and != indicate that the function returns true or false, respectively:

|  _expression1_      |     |  _expression2_            |
|---------------------|-----|---------------------------|
| 2x + x - 3 + 5      | ==  | 2\*x + x + (-3) + 5       |
| 2x + x - 3 + 5      | ==  | x\*2 + 1x + 5 - 3         |
| 2x + x - 3 + 5      | ==  | 3x + 2                    |
| 2(x + x - 3) + 5\*2 | ==  | 2(x + 1x - 3) + 2\*5      |
| 2(x + x - 3) + 5\*2 | ==  | (x + 1x - 3)2 + 2\*5      |
| 2(x + x - 3) + 5\*2 | ==  | (x + x\*1 - 3\*1)2 + 2\*5 |
| 2(x + x - 3) + 5\*2 | ==  | 5\*2 + (x + x + (-3))2    |


### algEquivTerms

__algEquivTerms__(_expression1_, _expression2_)
- __Arguments:__
    * _expression1_ - `<String>` An algebraic expression
    * _expression2_ - `<String>` An algebraic expression
- __Returns:__ `<Boolean>` - TRUE or FALSE
- __Description:__ Determine whether 2 algebraic expressions are equivalent when simplified to discrete terms. This function will declare 2 expressions equivalent if their differences are limited to order of commutative operands, redundant parentheses and notational variants (2\*x and 2x). 
  __Usage Examples:__

``` wiki
algEquivTerms(input, "4x+9")
```

returns true if the student input is "9 + 4x" but false if it's "9+2x+2x".

More examples of behavior, where == and != indicate that the function returns true or false, respectively:

|  _expression1_      |     |  _expression2_            |
|---------------------|-----|---------------------------|
| 2x + x - 3 + 5      | ==  | 2\*x + x + (-3) + 5       |
| 2x + x - 3 + 5      | ==  | x\*2 + 1x + 5 - 3         |
| 2x + x - 3 + 5      | !=  | 3x + 2                    |
| 2(x + x - 3) + 5\*2 | ==  | 2(x + 1x - 3) + 2\*5      |
| 2(x + x - 3) + 5\*2 | ==  | (x + 1x - 3)2 + 2\*5      |
| 2(x + x - 3) + 5\*2 | ==  | (x + x\*1 - 3\*1)2 + 2\*5 |
| 2(x + x - 3) + 5\*2 | ==  | 5\*2 + (x + x + (-3))2    |

### algEquivTermsSameOrder

__algEquivTermsSameOrder__(_expression1_, _expression2_)
- __Arguments:__
    * _expression1_ - `<String>` An algebraic expression
    * _expression2_ - `<String>` An algebraic expression
- __Returns:__ `<Boolean>` - TRUE or FALSE
- __Description:__ Determine whether 2 algebraic expressions are equivalent when simplified to discrete terms. This function will declare 2 expressions equivalent if their differences are limited to order of commutative factor, redundant parentheses and notational variants (2\*x and 2x). Unlike algEquivTerms, it will require that addends be in the same order. 
  __Usage Examples:__

``` wiki
algEquivTermsSameOrder(input, "4x+9")
```

returns true if the student input is "x\*4 + 9" but false if it's "9+4x" or "2x+2x+9"

More examples of behavior, where == and != indicate that the function returns true or false, respectively:

|  _expression1_      |     |  _expression2_            |
|---------------------|-----|---------------------------|
| 2x + x - 3 + 5      | ==  | 2\*x + x + (-3) + 5       |
| 2x + x - 3 + 5      | !=  | x\*2 + 1x + 5 - 3         |
| 2x + x - 3 + 5      | !=  | 3x + 2                    |
| 2(x + x - 3) + 5\*2 | ==  | 2(x + 1x - 3) + 2\*5      |
| 2(x + x - 3) + 5\*2 | ==  | (x + 1x - 3)2 + 2\*5      |
| 2(x + x - 3) + 5\*2 | ==  | (x + x\*1 - 3\*1)2 + 2\*5 |
| 2(x + x - 3) + 5\*2 | !=  | 5\*2 + (x + x + (-3))2    |

### algEval

__algEval__(_expression1_)
- __Arguments:__
    * _expression1_ - `<String>` An algebraic expression
- __Returns:__ `<Number>` - Result of evaluating the expression
- __Description:__ Attempt to evaluate an expression given the variable table and BRD-specific settings. 
  __Usage Examples:__

``` wiki
algEval("4x+9")
```

returns 41 if x=8 in the variable table.

### eval

Simplify an expression. 

> In most cases, it is unnecessary to use the eval function explicitly in formulas. Instead, you can use the expression itself as the formula, e.g., "input/2".
  __Usage Examples:__

``` wiki
eval(input/2)
```

returns 5 if the student input is 10.

### expressionMatches

Same as __algEquivalent__(_expression1_, _expression2_, true); see [algequiv, algEquivalent](#algequiv-algequivalent)

### isAlgValid

__isAlgValid__(_expression_)
- __Arguments:__
    * _expression_ - `<String>` An algebraic expression
- __Returns:__ `<Boolean>` - TRUE or FALSE
- __Description:__ Determine whether the argument is a valid algebraic expression.
  __Usage Examples:__

``` wiki
isAlgValid(input) 
```

returns true if the student input is "3y+2x+4"; returns false if the student input is "3y\*+2x+4".

[[Back to top|Arithmetic Expressions]]

__[[Next >> Logic Expressions|Logic Expressions]]__
