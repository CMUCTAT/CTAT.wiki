Formula Functions
=================

CTAT defines functions can be used in formulas to match student input and customize hint and error messages in example-tracing tutors. These formulas can be used in the **Edit Student Input Matching** dialog as shown in the example below:

![](http://ctat.pact.cs.cmu.edu/images/wiki/edit_sai-formula-last-eval.png)

For more information on how to use functions, see [[Generalizing an example-tracing tutor with formulas|using-formulas]]. Below are the functions provided by CTAT:

_Jump to_ **[A](#algequiv-algequivalent), [C](#chooserandomly), [D](#deliverdelayedfeedback), [E](#equals), [F](#firstnonnull), [G](#gcf), [H](#hasvalue), [I](#ifthen), [L](#last), [M](#matchwithoutprecision), [N](#not), [O](#or), [P](#plural), [Q](#quote), [R](#regexmatch), [S](#sum), [Math and String functions](#math-and-string-functions)**

-   [algEquiv, algEquivalent](#algequiv-algEquivalent)
-   [algEquivTerms](#algequivterms)
-   [algEquivTermsSameOrder](#algequivtermssameorder)
-   [algEval](#algeval)
-   [and](#and)
-   [assign](#assign)
-   [chooseRandomly](#chooserandomly)
-   [concat](#concat)
-   [constantsConform](#constantsconform)
-   [constantsDollar](#constantsdollar)
-   [deliverDelayedFeedback](#deliverdelayedfeedback)
-   [equals](#equals)
-   [eval](#eval)
-   [expressionMatches](#expressionMatches)
-   [firstNonNull](#firstnonnull)
-   [fmtDecimal](#fmtdecimal)
-   [fmtDollar](#fmtdollar)
-   [fmtNormal](#fmtnormal)
-   [gcf](#gcf)
-   [getDenominator](#getdenominator)
-   [getNumerator](#getnumerator)
-   [goToStartState](#gotostartstate)
-   [greaterThan](#greaterthan)
-   [hasValue](#hasvalue)
-   [ifThen](#ifthen)
-   [integerInRange](#integerinrange)
-   [isAlgValid](#isalgvalid)
-   [isInteger](#isinteger)
-   [isNumber](#isnumber)
-   [last](#last)
-   [lcm](#lcm)
-   [lessThan](#lessthan)
-   [matchWithoutPrecision](#matchwithoutprecision)
-   [matchWithPrecision](#matchwithprecision)
-   [memberOf](#memberof)
-   [mod](#mod)
-   [modf](#modf)
-   [not](#not)
-   [or](#or)
-   [plural](#plural)
-   [printf](#printf)
-   [quote](#quote)
-   [regExMatch](#regexmatch)
-   [round](#round)
-   [runProcess](#runprocess)
-   [sum](#sum)
-   [Math and String functions](#math-and-string-functions)

algEquiv, algEquivalent
-----------------------

**algEquiv**(_expression1_, _expression2_[, _sameOrder_]) or **algEquivalent**(_expression1_, _expression2_[, _sameOrder_])
  * **Arguments**:
    * _expression1_ - `<String>` An algebraic expression
    * _expression2_ - `<String>` An algebraic expression
    * _sameOrder_ - `<Boolean>` Whether to require terms to be in the same order [optional, default is false]
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Determine whether 2 algebraic expressions are equivalent when fully simplified. 

> Also callable from Jess code: `(algEquiv "expression1" "expression2")`.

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

> Also callable from Jess code: `(algEquivTerms "expression1" "expression2")` returns TRUE or FALSE.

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

> Also callable from Jess code: `(algEquivTermsSameOrder "expression1" "expression2")` returns TRUE or FALSE.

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

> Also callable from Jess code: `(algEval "expression1")` returns a number.

**Example Usage**

``` wiki
algEval("4x+9")
```

returns 41 if x=8 in the variable table.

and
---

**and**(_condition1_, _condition2_, _..._, _conditionN_)
  * **Arguments**:
    * _condition1_ ... _conditionN_ - `<Boolean>` Expressions that return TRUE or FALSE; all arguments are optional
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check if two or more conditions are true. Returns FALSE if any condition is not true. As a special case, if no argument is given, returns TRUE.

**Example Usage**

``` wiki
and(greaterThan(input,0),lessThan(input,100))
```

returns true if the student input is between 0 and 100.

assign
------

**assign**(_name_, _value_)
  * **Arguments**:
    * _name_ - `<String>` A variable name
    * _value_ - A value to assign to the variable (**Optional**)
  * **Returns**: The value of the variable if one is assigned; otherwise the result is undefined
  * **Description**: Mechanism for saving values in the current variable table, specific to the interpretation in whose context this function is called.

**Example Usage**

``` wiki
assign("myvar", "blue")
```

creates a variable (if none exists) with the name "myvar" and assigns the string value "blue".

``` wiki
assign("mynum", 50)
```

creates a variable (if none exists) with the name "mynum" and assigns the numeric value 50.

``` wiki
assign("myvar")
```

removes a variable (if any exists) by the given name "myvar".

chooseRandomly
--------------

**chooseRandomly**(_arg1_, _arg2_, ..., _argN_)
  * **Arguments**:
    * _arg1_ ... _argN_ - Values from which to choose. At least one argument is required; additional arguments are optional.
  * **Returns**: The randomly chosen value.
  * **Description**: Choose one of two or more argument values at random. Values can be strings, numbers, variables, etc.

``` wiki
chooseRandomly("x","y","z")
```
returns "x", "y", or "z".

concat
------

**concat**(_arg1_, _arg2_, ..., _argN_)
  * **Arguments**:
    * _arg1_ ... _argN_ - `<String>` Strings to concatenate. At least one argument is required; additional arguments are optional.
  * **Returns**: `<String>` - The result of concatenating all of the arguments as strings.
  * **Description**: Concatenate two or more strings into one string.

**Example Usage**

``` wiki
concat("You entered ",input," pizzas.")
```

returns "You entered 3 pizzas" if the student input is 3.

constantsConform
----------------

**constantsConform**(_expr_, _pattern1_, ..., _patternN_)
  * **Arguments**:
    * _expr_ - `<String>` An arithmetic expression with numbers
    * _pattern1_ ... _patternN_ - `<String>` Regular expressions; each number should match one or more patterns. At least one pattern is required; additional patterns are optional.
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check if the constants in an expression conform to one or more patterns. This can be used, e.g., to verify that all the numeric values in an equation are either integers or dollar amounts (d.dd).

**Example Usage**

``` wiki
constantsConform("15 + 8 = x","\d+")
```

``` wiki
constantsConform("24-x = 7.50","[0-9]+","[0-9][.][0-9][0-9]")
```

returns true if the numeric constants in the expression conform to at least one of the patterns.


constantsDollar
---------------

**constantsDollar**(_expr_)
  * **Arguments**:
    * _expr_ - `<String>` An arithmetic expression
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check that each number in an expression is either an integer or a dollars-and-cents (d.dd) value.

**Example Usage**

``` wiki
constantsDollar("25.00")
```

returns true.

``` wiki
constantsDollar("1.50 + 8")
```

returns true.

``` wiki
constantsDollar("1.5 + 8")
```

returns false.

deliverDelayedFeedback
----------------------

Send any delayed feedback messages.

equals
------

**equals**(_arg1_, _arg2_, ..., _argN_)
  * **Arguments**:
    * _arg1_ ... _argN_ - `<String>` or `<Number>` Values to compare. At least one argument is required; additional arguments are optional.
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check if two or more values are equal. 

**Example Usage**

``` wiki
equals(0, x, input)
```

returns false if the variable "x" is set to 0 but the student input is 1.

``` wiki
equals("addition", input)
```

returns true if the student input is "addition".

expressionMatches
-----------------

Same as **algEquivalent**(_expression1_, _expression2_, true); see [algequiv, algEquivalent](#algequiv-algequivalent)

eval
----

Simplify an expression. 

> In most cases, it is unnecessary to use the eval function explicitly in formulas. Instead, you can use the expression itself as the formula, e.g., "input/2".

**Example Usage**

``` wiki
eval(input/2)
```

returns 5 if the student input is 10.

firstNonNull
------------

**firstNonNull**(_arg1_, ..., _argN_)
  * **Arguments**:
    * _arg1_ ... _argN_ - Values to search. At least one argument is required; additional arguments are optional.
  * **Returns**: The left-most non-null argument value. If all values are null, null is returned.
  * **Description**: Search one or more argument values for the first non-null value.

**Example Usage**

``` wiki
firstNonNull(x, y, 0)
```

returns 5 if the variable "y" is set to 5 and the variable "x" has no value set.

fmtDecimal
----------

**fmtDecimal**(_number_, _precision_)
  * **Arguments**:
    * _number_ - `<Number>` A number to format
    * _precision_ - `<Integer>` Number of decimal places (**Optional**)
  * **Returns**: `<String>` - Formatted number
  * **Description**: Format a decimal number to have the given precision. If precision is zero, omits the decimal point (i.e., rounds to integer). If no precision is specified, precision defaults to 2.

**Example Usage**

``` wiki
fmtDecimal(input)
```

returns 5.56 if the student input is 5.559.

``` wiki
equals(fmtDecimal(input, 3),"3.101") 
```

returns true if the student input, when formatted to 3 decimal points, is equal to 3.101.

fmtDollar
---------

**fmtDollar**(_number_, _flags_)
  * **Arguments**:
    * _number_ - `<Number>` A number to format
    * _flags_ - `<String>` "I", "D", or "ID" (**Optional**)
  * **Returns**: `<String>` - Formatted number
  * **Description**: Format a decimal number to have 2 digits to the right of the decimal. If the _flags_ argument contains an "I", then return integer dollar amounts without the trailing ".00". If _flags_ contains a "D", then prefix a dollar sign. If the _flags_ argument contains an "ID", then return integer dollar amounts without the trailing ".00" and prefix a dollar sign. 

**Example Usage**

``` wiki
concat("You entered",fmtDollar(input),".") 
```

returns "You entered 11.02." if the student input is "11.015".

``` wiki
concat("You entered",fmtDollar(input,"D"),".") 
```

returns "You entered $3.00." if the student input is "3".

fmtNormal
---------

**fmtNormal**(_number_, _precision_)
  * **Arguments**:
    * _number_ - `<Number>` A number to format
    * _precision_ - `<Integer>` Number of significant digits (**Optional**)
  * **Returns**: `<String>` - Formatted number
  * **Description**: Format a number as a calculator would: as an integer if no fractional part; else with up to 6 digits right of the decimal point, but no trailing zeros.

**Example Usage**

``` wiki
fmtNormal(input) 
```

returns 1.333333 if the student input is 1.33333334.

``` wiki
fmtNormal(input, 2)
```

returns 9.46 if the student input is 09.4559

gcf
---

**gcf**(_number1_, _number2_)
  * **Arguments**:
    * _number1_ - `<Number>` A number
    * _number2_ - `<Number>` A number
  * **Returns**: `<Number>` - Returns the largest number that divides evenly into both numbers.
  * **Description**: Get the greatest common factor of 2 numbers. 

``` wiki
gcf(input,8)
```

returns 4 if the student input is 12.

getDenominator
--------------

**getDenominator**(_fraction_)
  * **Arguments**:
    * _fraction_ - `<String>` A fraction string formatted as "nnn/ddd"
  * **Returns**: `<String>` - Returns the denominator in a fraction string.
  * **Description**: Get the denominator from a fraction string.

``` wiki
getDenominator("13/687")
```

returns "687".

``` wiki
getDenominator("3 4/5")
```

returns "5".

getNumerator
------------

**getNumerator**(_fraction_)
  * **Arguments**:
    * _fraction_ - `<String>` A fraction string formatted as "nnn/ddd"
  * **Returns**: `<String>` - Returns the numerator in a fraction string.
  * **Description**: Get the numerator from a fraction string.

``` wiki
getNumerator("13/687")
```

returns "13".

``` wiki
getNumerator("3 4/5")
```

returns "4".

goToStartState
--------------

Return the graph to the start state.

greaterThan
-----------

**greaterThan**(_value1_, _value2_)
  * **Arguments**:
    * _value1_ - `<String>` or `<Number>` A value to compare
    * _value2_ - `<String>` or `<Number>` A value to compare
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check if _value1_ is greater than _value2_. Returns true if the first value is greater than the second, false otherwise. If the values cannot both be converted to numbers, then compares lexicographically, ignoring case.

``` wiki
greaterThan(input, 9)
```

returns true if the student input is "10".


hasValue
--------

**hasValue**(_arg1_, ..., _argN_)
  * **Arguments**:
    * _arg1_ ... _argN_ - Variables to check. At least one argument is required; additional arguments are optional.
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check if all arguments have a value set (are non-null).

**Example Usage**

``` wiki
hasValue(link1.input,link3.input) 
```

returns true if the student has entered input for both link1 and link3.

ifThen
------

**ifThen**(_condition_, _thenValue_, _elseValue_)
  * **Arguments**:
    * _condition_ - `<Boolean>` A statement that returns TRUE or FALSE
    * _thenValue_ - Value to return if _condition_ evaluates to true
    * _elseValue_ - Value to return if _condition_ evaluates to false
  * **Returns**: Returns _thenValue_ if test is true, _elseValue_ otherwise.
  * **Description**: Simulate an if-then-else statement. 

**Example Usage**

``` wiki
ifThen(greaterThan(input,9), input - 10, 0) 
```

returns 2 if the student input is 12 (i.e., greater than 9), and returns 0 if the student input is 5 (i.e., not greater than 9).

integerInRange
--------------

**integerInRange**(_number_, _floor_, _ceiling_)
  * **Arguments**:
    * _number_ - `<Number>` Number to test; will convert to integer
    * _floor_ - `<Number>` Low end of the range; will convert to integer
    * _ceiling_ - `<Number>` High end of the range; will convert to integer
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check whether an integer is within the range specified by the arguments, inclusive. Returns false if _number_ is null. Returns true if _number_ is greater than or equal to _floor_ **and** _number_ is less than or equal to _ceiling_.

**Example Usage**

``` wiki
integerInRange(input, 0, 9.99) 
```

returns true if the student input is 0, 9.99, or any number in between.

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

isInteger
---------

**isInteger**(_value_, _toStringOk_)
  * **Arguments**:
    * _value_ - `<Number>` Number to test
    * _toStringOk_ - `<Boolean>` Allow the value to be a string (e.g., "25"); if false, value must be numeric (**Optional**)
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Test if the argument is an integer. If _toStringOk_ is not specified, _toStringOk_ defaults to true. Returns true if the argument can be interpreted as an integer, false otherwise.

**Example Usage**

``` wiki
isInteger(input) 
```

returns true if the student input is 3.0; returns false if the student input is 3.5.

``` wiki
isInteger(x,false) 
```

returns true if x is 10; returns false if x is "10".

isNumber
--------

**isNumber**(_value_, _toStringOk_)
  * **Arguments**:
    * _value_ - `<Number>` Number to test
    * _toStringOk_ - `<Boolean>` Allow the value to be a string (e.g., "4.20"); if false, value must be numeric (**Optional**)
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Test if the argument is an number. If _toStringOk_ is not specified, _toStringOk_ defaults to true. Returns true if the argument can be interpreted as an number, false otherwise.

**Example Usage**

``` wiki
isNumber(x) 
```

returns true if x is an integer or decimal value; returns false otherwise.

``` wiki
isNumber(input,true) 
```

returns true if the student input is, for example, "6" or 6.5; returns false if the student input is 12x.

last
----

**last**(_arg1_, ..., _argN_)
  * **Arguments**:
    * _arg1_ ... _argN_ - Arguments to evaluate. At least one argument is required; additional arguments are optional.
  * **Returns**: The evaluation of argument _argN_
  * **Description**: Evaluates arguments sequentially and returns the evaluation of the last argument. This function can be used when you want to execute some other functions for their side effects but return an arbitrary value. 

**Example Usage**

``` wiki
last(assign("firstName", "fred"), input)
```
assign the String value "fred" to variable firstName and return the student's input.

lcm
---

**lcm**(_number1_, _number2_)
  * **Arguments**:
    * _number1_ - `<Number>` A number
    * _number2_ - `<Number>` A number
  * **Returns**: `<Number>` - Returns the smallest number that is a multiple of both numbers.
  * **Description**: Get the least common multiple of 2 numbers. 

**Example Usage**

``` wiki
lcm(6, input)
```
returns 12 if the student input is 4.

lessThan
--------

**lessThan**(_value1_, _value2_)
  * **Arguments**:
    * _value1_ - `<String>` or `<Number>` A value to compare
    * _value2_ - `<String>` or `<Number>` A value to compare
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check if _value1_ is less than _value2_. Returns true if the first value is less than the second, false otherwise. If the values cannot both be converted to numbers, then compares lexicographically, ignoring case.

``` wiki
lessThan(input, 10)
```

returns false if the student input is "10".

matchWithoutPrecision
---------------------

**matchWithoutPrecision**(_value_, _number_)
  * **Arguments**:
    * _value_ - `<Number>` Numeric value to test; if more precise than number, this value will be rounded before it is compared to number.
    * _number_ - `<Number>` Number to match against
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check if _value_ matches _number_ exactly or matches after rounding if _value_ is more precise than _number_.

**Example Usage**

``` wiki
matchWithoutPrecision(input, 10) 
```

returns true if the student input is 9.99.

matchWithPrecision
------------------

**matchWithPrecision**(_value_, _number_)
  * **Arguments**:
    * _value_ - `<Number>` Numeric value to test; if more precise than number, this value will be rounded before it is compared to number.
    * _number_ - `<Number>` Number to match against
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check if _value_ matches _number_ numerically and also has the same precision.


``` wiki
matchWithPrecision(input, .5) 
```
returns true if student input is 0.5, and returns false if student input is 0.51.

memberOf
--------

**memberOf**(_value_, _arg1_, ..., _argN_)
  * **Arguments**:
    * _value_ - Value to check.
    * _arg1_ ... _argN_ - Values to compare against the first argument. At least one argument is required; additional arguments are optional.
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Check if the first argument _value_ is equal to any of the other arguments.

**Example Usage**

``` wiki
memberOf(input, x, y, z) 
```

returns true if the student input is "x", "y", or "z".

mod
---

**mod**(_n_, _m_)
  * **Arguments**:
    * _n_ - `<Number>` Dividend; if not an integer, will convert to integer by rounding.
    * _m_ - `<Number>` Divisor (i.e., modulus); if not an integer, will convert to integer by rounding.
  * **Returns**: `<Number>` - The remainder of _n_ divided by _m_
  * **Description**: Remainder function.

**Example Usage**

``` wiki
mod(input, 4) 
```

returns 2 as the remainder if the student input is 9.99.

modf
----

**modf**(_n_, _m_)
  * **Arguments**:
    * _n_ - `<Number>` Dividend; if not an integer, will convert to integer by rounding.
    * _m_ - `<Number>` Divisor (i.e., modulus); if not an integer, will convert to integer by rounding.
  * **Returns**: `<Number>` - The floating-point remainder of _n_ divided by _m_
  * **Description**: Remainder function.

**Example Usage**

``` wiki
modf(input, 5) 
```

returns 0.3 if the student input is 10.3.

not
---

**not**(_condition_)
  * **Arguments**:
    * _condition_ - `<Boolean>` A statement that returns TRUE or FALSE
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Function to simulate a negation operator. Returns true if _condition_ is false, false if _condition_ is true.

**Example Usage**

``` wiki
not(equals(input, 10)) 
```

returns true if the student input is not 10 (i.e., the **equals** function returns false).

or
--

**or**(_condition1_, ..., _conditionN_)
  * **Arguments**:
    * _condition1_ ... _conditionN_ - `<Boolean>` Statements that return TRUE or FALSE. At least one condition is required; additional conditions are optional.
  * **Returns**: `<Boolean>` - TRUE or FALSE
  * **Description**: Returns true if any condition is true, false otherwise.

**Example Usage**

``` wiki
or(equals(input, 10),equals(input, 5)) 
```

returns true if the student input is 10 or 5.

plural
------

**plural**(_count_, _word_)
  * **Arguments**:
    * _count_ - `<Integer>` A value specifying whether or not to pluralize word. If count &lt; 2, return _word_, otherwise return the plural form of _word_.
    * _word_ - `<String>` A string 
    * _suffixToStrip_ - `<String>` Characters to remove from the end of the word (**Optional**)
    * _suffixToAdd_ - `<String>` Characters to add to the end of the word (**Optional**)
  * **Returns**: `<String>` - Singular or plural form of a word
  * **Description**: Under control of a given count, return the singular or plural form of a word. If the given count is greater than one, make the given word plural by adding an "s". If the given count is greater than one and a suffix to remove and add are specified, make the given word plural by removing a given suffix and appending a different one.

**Example Usage**

``` wiki
plural(2, "apple") 
```

returns "apples" as the plural form of "apple".

``` wiki
plural(2, "datum", "um", "a") 
```

returns "data" as the plural form of "datum".

printf
------

Format a string with optional arguments inserted, using C-style "%" format specifiers.

**Example Usage**

``` wiki
printf("You have %d %s.", value1+value2, "books") 
```

returns "You have 6 books." when value1 is 2 and value2 is 4.

quote
-----

**quote**(_text_)
  * **Arguments**:
    * _text_ - `<String>` A string to quote
  * **Returns**: `<String>` - Returns string, quoted. 
  * **Description**: Quote a given string. Embedded double-quotes are escaped by backslashes.

**Example Usage**

``` wiki
concat("How many ",quote(input), " dogs?") 
```

returns "How many "big" dogs?" when the student input is "big".

regExMatch
----------

**regExMatch**(_pattern_, _teststr_, _flags_)
  * **Arguments**:
    * _pattern_ - `<String>` A regular expression
    * _teststr_ - `<String>` A string to test
    * _flags_ - `<String>` Case-insensitive letters for flags for regular expression patterns (**Optional**)
  * **Returns**: `<Boolean>` - TRUE or FALSE. 
  * **Description**: Test whether a regular expression accepts a test string.

**Flags**

-   'i': CASE\_INSENSITIVE;
-   'm': MULTILINE;
-   'u': UNICODE\_CASE;

**Example Usage**

``` wiki
regExMatch("x|y", input, "i") 
```

returns true if the student input is "x", "X", "y", or "Y".

round
-----

**round**(_n_)
  * **Arguments**:
    * _n_ - `<Number>` A number.
  * **Returns**: `<Integer>` - An integer.
  * **Description**: Round a number to the closest integer.

**Example Usage**

``` wiki
round(input) 
```

returns 3 if the student input is 2.59.

runProcess
----------

Experimental class for running an external process.

sum
---

**sum**(_arg1_, ..., _argN_)
  * **Arguments**:
    * _arg1_ ... _argN_ - `<Number>` Numbers to add. At least one argument is required; additional arguments are optional.
  * **Returns**: `<Number>` - the sum of all arguments
  * **Description**: Add two or more values and return the result.

**Example Usage**
``` wiki
sum(input, value1) 
```

returns 10 if the student input is "4" and value1 is 6.

Math and String functions
-----------------------
CTAT supports basic Math and String functions commonly defined in Java and JavaScript. Properties and constants, such as `Math.PI`, are not generally supported, though some may work in JavaScript. For convenience, links to the Java documentation are provided below:
-   <a href="http://docs.oracle.com/javase/7/docs/api/java/lang/Math.html" class="ext-link"><span class="icon"> </span>java.lang.Math</a>
-   <a href="http://docs.oracle.com/javase/7/docs/api/java/lang/String.html" class="ext-link"><span class="icon"> </span>java.lang.String</a>

**Example Usage**
``` wiki
equals(input, Math.sqrt(value1)) 
```

returns true if the student input is "5" and value1 is 25.

``` wiki
String.toLowerCase(input) 
```

returns "e" if the student input is "E".

**[[Back to top|Formula Functions]]**