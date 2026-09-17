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

Some of the functions below take one or a list of transformation rules, and they apply those rules to expressions given as arguments. These rules correspond to algebra axioms or theorems. Here's a list of the rules that can be applied to expressions. The transformation formulas below are considered formula schemas, in that the variables can be consistently substituted with any other expressions.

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


algEquiv, algEquivalent
-----------------------

**algEquiv**(_expression1_, _expression2_[, _sameOrder_]) or **algEquivalent**(_expression1_, _expression2_[, _sameOrder_])
  * **Arguments**:
    * _expression1_ - `<String>` An algebraic expression
    * _expression2_ - `<String>` An algebraic expression
    * _sameOrder_ - `<Boolean>` Whether to require terms to be in the same order [optional, default is false]
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Determine whether 2 algebraic expressions are equivalent when fully simplified. 

**Example Usage**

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


algEquivTerms
-------------

**algEquivTerms**(_expression1_, _expression2_)
  * **Arguments**:
    * _expression1_ - `<String>` An algebraic expression
    * _expression2_ - `<String>` An algebraic expression
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Determine whether 2 algebraic expressions are equivalent when simplified to discrete terms. This function will declare 2 expressions equivalent if their differences are limited to order of commutative operands, redundant parentheses and notational variants (2\*x and 2x). 

**Example Usage**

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

algEquivTermsSameOrder
----------------------

**algEquivTermsSameOrder**(_expression1_, _expression2_)
  * **Arguments**:
    * _expression1_ - `<String>` An algebraic expression
    * _expression2_ - `<String>` An algebraic expression
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Determine whether 2 algebraic expressions are equivalent when simplified to discrete terms. This function will declare 2 expressions equivalent if their differences are limited to order of commutative factor, redundant parentheses and notational variants (2\*x and 2x). Unlike algEquivTerms, it will require that addends be in the same order. 

**Example Usage**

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

algEval
-------

**algEval**(_expression1_)
  * **Arguments**:
    * _expression1_ - `<String>` An algebraic expression
  * **Returns**: `<Number>` - Result of evaluating the expression
  * **Description**: Attempt to evaluate an expression given the variable table and BRD-specific settings. 

**Example Usage**

``` wiki
algEval("4x+9")
```

returns 41 if x=8 in the variable table.

eval
----

Simplify an expression. 

> In most cases, it is unnecessary to use the eval function explicitly in formulas. Instead, you can use the expression itself as the formula, e.g., "input/2".

**Example Usage**

``` wiki
eval(input/2)
```

returns 5 if the student input is 10.

expressionMatches
-----------------

Same as **algEquivalent**(_expression1_, _expression2_, true); see [algequiv, algEquivalent](#algequiv-algequivalent)

isAlgValid
----------

**isAlgValid**(_expression_)
  * **Arguments**:
    * _expression_ - `<String>` An algebraic expression
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Determine whether the argument is a valid algebraic expression.

**Example Usage**

``` wiki
isAlgValid(input) 
```

returns true if the student input is "3y+2x+4"; returns false if the student input is "3y\*+2x+4".

[[Back to top|Arithmetic Expressions]]

**[[Next >> Logic Expressions|Logic Expressions]]**
