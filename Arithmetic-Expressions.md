-   [algEquiv, algEquivalent](#algequiv-algEquivalent)
-   [algEquivTerms](#algequivterms)
-   [algEquivTermsSameOrder](#algequivtermssameorder)
-   [algEval](#algeval)
-   [eval](#eval)
-   [expressionMatches](#expressionMatches)
-   [isAlgValid](#isalgvalid)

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

CTAT defines functions can be used in formulas to match student input and customize hint and error messages in example-tracing tutors. These formulas can be used in the CTAT link editor.

Many of the functions below return `null` if any of their arguments are not proper values for the function.

For more information on how to use functions in example-tracing tutors, see [[Generalizing an example-tracing tutor with formulas|using-formulas]]. Below are the functions provided by CTAT:

## Index

- [Numbers](#numbers)
   * [sum](#sum)
   * [mod](#mod)
   * [isFactor](#isfactor)
   * [isMultiple](#ismultiple)
   * [isUnit](#isunit)
   * [isAny](#isany)
   * [gcf](#gcf)
   * [lcm](#lcm)
   * [inRange](#inrange)
   * [integerInRange](#integerinrange)
- [Number String Formatting](#number-string-formatting)
   * [fmtDecimal](#fmtdecimal)
   * [fmtNormal](#fmtnormal)
   * [fmtDollar](#fmtdollar)
- [Number String Tests](#number-string-tests)
   * [dollarEquals](#dollarequals)
   * [matchWithoutPrecision](#matchwithoutprecision)
   * [matchWithPrecision](#matchwithprecision)
   * [constantsConform](#constantsconform)
   * [constantsDollar](#constantsdollar)
- [String Values](#string-values)
   * [isInteger](#isinteger)
   * [isNumber](#isnumber)
   * [isVar](#isvar)
- [Fraction Strings](#fraction-strings)
   * [makeFraction](#makefraction)
   * [getSign](#getsign)
   * [getWhole](#getwhole)
   * [getNumerator](#getnumerator)
   * [getDenominator](#getdenominator)
   * [convertToMixed](#converttomixed)
   * [convertToImproper](#converttoimproper)
   * [evaluateFraction](#evaluatefraction)
   * [simplifyFraction](#simplifyfraction)
   * [simplifiedFraction](#simplifiedfraction)
   * [fractionEquals](#fractionequals)
   * [simplifiedFractionEquals](#simplifiedfractionequals)
   * [rationalEquals](#rationalequals)
- [Division Strings](#division-strings)
   * [getDividend](#getdividend)
   * [getDivisor](#getdivisor)
   * [divEvaluate](#divevaluate)
- [Quantity Strings](#quantity-strings)
   * [matchQuantNumber](#matchquantnumber)
   * [matchQuantUnit](#matchquantunit)
- [Strings](#strings)
   * [quote](#quote)
   * [compact](#compact)
   * [equalsIgnoreCase](#equalsignorecase)
   * [replaceFirst](#replacefirst)
   * [replaceAll](#replaceall)
   * [regExMatch](#regexmatch)
   * [rm1coeff](#rm1coeff)
- [Sets](#sets)
   * [setMatches](#setmatches)
- [Point Strings](#point-strings)
   * [pointInRange](#pointinrange)
   * [hasPoint](#haspoint)
- [Words](#words)
   * [plural](#plural)
- [Value Lists](#value-lists)
   * [first](#first)
   * [last](#last)
   * [chooseRandomly](#chooserandomly)
   * [firstNonNull](#firstnonnull)
   * [valueOrZero](#valueorzero)
   * [hasValue](#hasvalue)
- [Value Tests](#value-tests)
   * [equals](#equals)
   * [memberOf](#memberof)
- [Math and String functions](#math-and-string-functions)

## Numbers

These functions perform additional usual operations or tests on numbers.

### sum

__sum__(_numbers_...)
* __Arguments:__
  * _numbers...:_ `<Number>` or `<String>` - values to add, either as numbers or as strings; at least one argument is required; additional arguments are optional
* __Result:__ `<Number>` - the sum of all arguments
* __Description:__ Adds two or more values and returns the result.
* __Usage Exaples:__

  ```js
  sum("4", 6)
  ```
  => `10`

### mod

__mod__(_number1_, _number2_)
* __Arguments:__
  * _number1:_ `<Number>` or `<String>` - dividend; if not an integer, will be converted to integer by rounding
  * _number2:_ `<Number>` or `<String>` - divisor (i.e. modulus); if not an integer, will be converted to integer by rounding
* __Result:__ `<Number>` - the remainder of _number1_ divided by _number2_
* __Description:__ Returns the remainder of _number1_ divided by _number2_, after rounding them to integers. Similar to remainder function.
* __Usage Exaples:__

  ```js
  mod("9.99", 4)
  ```
  => `2`

### isFactor

__isFactor__(_number1_, _number2_)
* __Arguments:__
  * _number1:_ `<Number>` or `<String>` - factor
  * _number2:_ `<Number>` or `<String>` - whole
* __Result:__ `<Boolean>` - a boolean value indicating whether _number1_ is a factor of _number2_
* __Description:__ Returns a boolean value that tests whether _number1_ is a factor of _number2_, that is whether `number2 % number1 == 0`.
* __Usage Exaples:__

  ```js
  isFactor("5.1", 10.2)
  ```
  => `true`

### isMultiple

__isMultiple__(_number1_, _number2_)
* __Arguments:__
  * _number1:_ `<Number>` or `<String>` - whole
  * _number2:_ `<Number>` or `<String>` - factor
* __Result:__ `<Boolean>` - a boolean value indicating whether _number1_ is a multiple of _number2_
* __Description:__ Returns a boolean value that tests whether _number1_ is a multiple of _number2_, that is whether `number1 % number2 == 0`.
* __Usage Exaples:__

  ```js
  isMultiple("10.2", 5.1)
  ```
  => `true`

### isUnit

__isUnit__(_number_)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
* __Result:__ `<Boolean>` - a boolean value indicating whether _number_ is equal to 1
* __Description:__ Returns a boolean value that tests whether _number_ is equal to 1.
* __Usage Exaples:__

  ```js
  isUnit("1.0")
  ```
  => `true`

### isAny

__isAny__(_number1_, _number2_)
* __Arguments:__
  * _number1:_ `<Number>` or `<String>` - first number
  * _number2:_ `<Number>` or `<String>` - second number
* __Result:__ `<Boolean>` - a boolean value indicating whether _number1_ is either a factor or a multiple of _number2_, or is a unit
* __Description:__ Returns a boolean value that tests whether _number1_ is either a factor or a multiple of _number2_, or is a unit. So it performs `isFactor(number1, number2) || isMultiple(number1, number2) || isUnit(number1)`.
* __Usage Exaples:__

  ```js
  isAny("10.2", 5.1)
  ```
  => true

  ```js
  isAny("5.1", 10.2)
  ```
  => true

  ```js
  isAny("1.0")
  ```
  => `true`

### gcf

__gcf__(_number1_, _number2_)
* __Arguments:__
  * _number1:_ `<Number>` or `<String>` - first number
  * _number2:_ `<Number>` or `<String>` - second number
* __Result:__ `<Number>` - the the greatest common factor of _number1_ and _number2_
* __Description:__ Returns the largest number that divides evenly into both _number1_ and _number2_. 

  ```js
  gcf(12, 8)
  ```
  => `4`

### lcm

__lcm__(_number1_, _number2_)
* __Arguments:__
  * _number1:_ `<Number>` or `<String>` - first number
  * _number2:_ `<Number>` or `<String>` - second number
* __Result:__ `<Number>` - the least common multiple of _number1_ and _number2_
* __Description:__ Returns the smallest number that is a multiple of both _number1_ and _number2_. 
* __Usage Exaples:__

  ```js
  lcm(6, 4)
  ```
  => `12`

### inRange

__inRange__(_number_, _floor = -Infinity_, _ceiling = Infinity_)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _floor:_ `<Number>` or `<String>` - low end of the range
  * _ceiling:_ `<Number>` or `<String>` - high end of the range
* __Result:__ `<Boolean>` - boolean indicating if the _number_ is in the given range
* __Description:__ Checks whether a number is within the range specified by the arguments, inclusive. Returns `false` if _number_ is null. Returns `true` if _number_ is greater than or equal to _floor_ and _number_ is less than or equal to _ceiling_.
* __Usage Exaples:__

  ```js
  inRange(10, 0, 9.5) 
  ```
  => `false`

### integerInRange

__integerInRange__(_number_, _floor = -Infinity_, _ceiling = Infinity_)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test; will be rounded to integer
  * _floor:_ `<Number>` or `<String>` - low end of the range; will be rounded to integer
  * _ceiling:_ `<Number>` or `<String>` - high end of the range; will be rounded to integer
* __Result:__ `<Boolean>` - boolean indicating if the _number_ is in the given integer range
* __Description:__ Checks whether an integer is within the range specified by the arguments, inclusive. Returns `false` if _number_ is null. Returns `true` if _number_ is greater than or equal to _floor_ and _number_ is less than or equal to _ceiling_, after rounding all arguments to integers.
* __Usage Exaples:__

  ```js
  integerInRange(10, 0, 9.5) 
  ```
  => `true`

## Number String Formatting

### fmtDecimal

__fmtDecimal__(_number_, _precision = 2_)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to format
  * _precision:_ `<Number>` or `<String>` - number (integer) of decimal places (optional, defaults to `2`)
* __Result:__ `<String>` - formatted number string
* __Description:__ Returns a string representing a decimal number with the given precision. If precision is zero, omits the decimal point (i.e., rounds to integer). Precision defaults to 2.
* __Usage Exaples:__

  ```js
  fmtDecimal(5.559)
  ```
  => `"5.56"`

  ```js
  fmtDecimal(3.10145, 3) == "3.101" 
  ```
  => `true`

### fmtNormal

__fmtNormal__(_number_, _precision = 6_)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to format
  * _precision:_ `<Number>` or `<String>` - number (integer) of significant digits (optional, defaults to `6`)
* __Result:__ `<String>` - formatted number string
* __Description:__ Returns a string representing a number formatted as a calculator would: as an integer if no fractional part; else with up to 6 decimals, but no trailing zeros.
* __Usage Exaples:__

  ```js
  fmtNormal(1.33333334) 
  ```
  => `"1.333333"`

  ```js
  fmtNormal("09.4559", 2)
  ```
  => `"9.46"`

### fmtDollar

__fmtDollar__(_number_, _flags = ""_)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to format
  * _flags:_ `<String>` - "i" or "d", or both (optional, defaults to none)
* __Result:__ `<String>` - formatted number string
* __Description:__ Returns a string representing a decimal number with 2 digits to the right of the decimal. If the _flags_ argument contains an "i", then the string only has the integer dollar amount without the trailing ".00". If _flags_ contains a "d", then the string is prefixed with a dollar sign.
* __Usage Exaples:__

  ```js
  concat("You entered ", fmtDollar("11.015"), ".") 
  ```
  => `"You entered 11.02."`

  ```js
  concat("You entered ", fmtDollar("3", "d"), ".") 
  ```
  => `"You entered $3.00."`

## Number String Tests

### dollarEquals

__dollarEquals__(_number_, _values..._)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _values...:_ `<Number>...`  or `<String>...` - numeric values to test against
* __Result:__ `<Boolean>` - a boolean indicating whether the given _number_ is equal to any of the _values..._
* __Description:__ Returns a boolean which indicates if the given _number_ formatted as a dollar amount is equal to any of the _values..._ formatted as dollar amounts.
* __Usage Exaples:__

  ```js
  dollarEquals(9.99, 10)
  ```
  => `true`

  ```js
  dollarEquals(9.999, 10)
  ```
  => `true`

### matchWithoutPrecision

__matchWithoutPrecision__(_number_, _value_)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _value:_ `<Number>` or `<String>` - numeric value to match against
* __Result:__ `<Boolean>` - boolean indicating if number matches value
* __Description:__ Returns a boolean indicating if _number_ matches _value_; if _number_ is more precise than _value_, it will be rounded before it is compared to _value_.
* __Usage Exaples:__

  ```js
  matchWithoutPrecision(9.99, 10) 
  ```
  => `true`

  ```js
  matchWithoutPrecision(9.99, 9.999) 
  ```
  => `false`

### matchWithPrecision

__matchWithPrecision__(_number_, _value_)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _value:_ `<Number>` or `<String>` - numeric value to match against
* __Result:__ `<Boolean>` - boolean indicating if number matches value
* __Description:__ Returns a boolean indicating if _number_ matches _value_ numerically and also has the same precision.
* __Usage Exaples:__

  ```js
  matchWithPrecision(0.5, .5) 
  ```
  => `true`

  ```js
  matchWithPrecision(0.51, .5) 
  ```
  => `false`

### constantsConform

__constantsConform__(_expression_, _patterns..._)
* __Arguments:__
  * _expression:_ `<String>` - arithmetic expression
  * _patterns...:_ `<String>` - regular expressions; At least one pattern is required; additional patterns are optional.
* __Result:__ `<Boolean>` - boolean indicating if each number in the _expression_ matches at least one of the _patterns..._
* __Description:__ Returns a boolean indicating if the numbers in the _expression_ conform to one or more of the _patterns..._. This can be used, e.g., to verify that all the numeric values in an equation are either integers or dollar amounts ("d.dd").
* __Usage Exaples:__

  ```js
  constantsConform("15 + 8 = x", "\\d+")
  ```
  => `true`

  ```js
  constantsConform("24-x = 7.50", "[0-9]+", "[0-9][.][0-9][0-9]")
  ```
  => `true`

### constantsDollar

__constantsDollar__(_expression_)
* __Arguments:__
  * _expression:_ `<String>`  - arithmetic expression
* __Result:__ `<Boolean>` - boolean indicating if numbers are either integers or dollar amounts
* __Description:__ Returns a boolean indicating if each number in _expression_ is either an integer or a dollars-and-cents ("d.dd") value.
* __Usage Exaples:__

  ```js
  constantsDollar("25.00")
  ```
  => `true`

  ```js
  constantsDollar("1.50 + 8")
  ```
  => `true`

  ```js
  constantsDollar("1.5 + 8")
  ```
  => `false`

## String Values

### isInteger

__isInteger__(number, _stringOk = true_)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _stringOk:_ `<Boolean>` - option to accept strings (defaults to `true`)
* __Result:__ `<Boolean>` - boolean indicating if _number_ is an integer
* __Description:__ Returns a boolean that indicates if _number_ can be interpreted as an integer. _stringOk_ is an option to accept a numberic string as argument (defaults to `true`).
* __Usage Exaples:__

  ```js
  isInteger(3.0)
  ```
  => `true`

  ```js
  isInteger(3.5)
  ```
  => `false`

  ```js
  isInteger(10, false)
  ```
  => `true`

  ```js
  isInteger("10", false)
  ```
  => `false`

### isNumber

__isNumber__(_number_, _stringOk = true_)
* __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _stringOk:_ `<Boolean>` - option to accept strings (defaults to `true`)
* __Result:__ `<Boolean>` - boolean indicating if _number_ is a number
* __Description:__ Returns a boolean that indicates if _number_ can be interpreted as a number. _stringOk_ is an option to accept a numberic string as argument (defaults to `true`).
* __Usage Exaples:__

  ```js
  isNumber(34.56)
  ```
  => `true`

  ```js
  isNumber("34.56")
  ```
  => `true`

  ```js
  isNumber(6.5, false)
  ```
  => `true`

  ```js
  isNumber("6.5", false)
  ```
  => `false`

### isVar

__isVar__(_string_)
* __Arguments:__
  * _string:_ `<String>` - string to test
* __Result:__ `<Boolean>` - boolean indicating if _string_ is a variable
* __Description:__ Returns a boolean that indicates if _string_ can be interpreted as a single letter variable. The string can be padded with spaces.
* __Usage Exaples:__

  ```js
  isVar("x") 
  ```
  => `true`

  ```js
  isVar(" x ")
  ```
  => `true`

  ```js
  isVar("2")
  ```
  => `false`

  ```js
  isVar("x2") 
  ```
  => `false`

## Fraction Strings

### makeFraction

__makeFraction__(_sign = ""_, _whole = 0_, _numerator_, _denominator = 1_)
* __Arguments:__
  * _sign:_ `<String>` - a sign string (one of `"+"`, `"-"`, `""`)
  * _whole:_ `<Number>` or `<String>` - the whole (integer) part of a mixed fraction
  * _numerator:_ `<Number>` or `<String>` - the numerator
  * _denominator:_ `<Number>` or `<String>` - the denominator
* __Result:__ `<String>` a string representing a fraction with the given components
* __Description:__ Returns a string which represents the fraction composed of the given arguments. _sign_, _whole_, and _denominator_ are optional and default to `""`, `0`, and `1` respectively. _denominator_ can be missing only if _whole_ is also missing. So if only two numbers are provided, they are interpreted as numerator and denominator.
 __Usage Exaples:__

  ```js
  makeFraction("13", "687")
  ```
  => `"13/687"`

  ```js
  makeFraction("-", "13", "687")
  ```
  => `"-13/687"`

  ```js
  makeFraction("-", "3", "13", "687")
  ```
  => `"-3 13/687"`

### getSign

__getSign__(_fraction_)
* __Arguments:__
  * _fraction:_ `<String>` - fraction string formatted as "nnn/ddd" or "iii nnn/ddd"
* __Result:__ `<String>` - the sign string
* __Description:__ Returns a string representing the sign of _fraction_, which is expected to represent a simple fraction ("nnn/ddd") or a mixed fraction ("iii nnn/ddd"). Returns an empty string if the sign is missing, or `null` if the argument is not a valid fraction representation.
* __Usage Exaples:__

  ```js
  getSign("13/687")
  ```
  => `""`

  ```js
  getSign("-3 4/5")
  ```
  => `"-"`

### getWhole

__getWhole__(_fraction_)
* __Arguments:__
  * _fraction:_ `<String>` - fraction string formatted as "nnn/ddd" or "iii nnn/ddd"
* __Result:__ `<String>` - the whole string
* __Description:__ Returns a string representing the whole part of _fraction_, which is expected to represent a simple fraction ("nnn/ddd") or a mixed fraction ("iii nnn/ddd"). Returns `"0"` if _fraction_ is a simple fraction, or `null` if the argument is not a valid fraction representation.
* __Usage Exaples:__

  ```js
  getWhole("13/687")
  ```
  => `""`

  ```js
  getWhole("-3 4/5")
  ```
  => `"-3"`

### getNumerator

__getNumerator__(_fraction_)
* __Arguments:__
  * _fraction:_ `<String>` - fraction string formatted as "nnn/ddd" or "iii nnn/ddd"
* __Result:__ `<String>` - the numerator string
* __Description:__ Returns a string representing the numerator of _fraction_, which is expected to represent a simple fraction ("nnn/ddd") or a mixed fraction ("iii nnn/ddd"). Returns `null` if the argument is not a valid fraction representation.
* __Usage Exaples:__

  ```js
  getNumerator("13/687")
  ```
  => `"13"`

  ```js
  getNumerator("-3 4/5")
  ```
  => `"4"`

### getDenominator

__getDenominator__(_fraction_)
* __Arguments:__
  * _fraction:_ `<String>` - fraction string formatted as "nnn/ddd" or "iii nnn/ddd"
* __Result:__ `<String>` - the denominator string
* __Description:__ Returns a string representing the denominator of _fraction_, which is expected to represent a simple fraction ("nnn/ddd") or a mixed fraction ("iii nnn/ddd"). Returns `null` if the argument is not a valid fraction representation.
* __Usage Exaples:__

  ```js
  getDenominator("13/687")
  ```
  => `"687"`.

  ```js
  getDenominator("-3 4/5")
  ```
  => `"5"`.

### convertToMixed

__convertToMixed__(_fraction_)
* __Arguments:__
  * _fraction:_ `<String>` - fraction string to convert
* __Result:__ `<String>` - converted mixed fraction string
* __Description:__ Returns a string representing the same fraction value as _fraction_, but as a mixed fraction in case its value is larger than 1.
* __Usage Exaples:__

  ```js
  convertToMixed("4/33")
  ```
  => `"4/33"`

  ```js
  convertToMixed("4/3")
  ```
  => `"1 1/3"`

  ```js
  convertToMixed("4")
  ```
  => `"4"`

### convertToImproper

__convertToImproper__(_fraction_)
* __Arguments:__
  * _fraction:_ `<String>` - fraction string to convert
* __Result:__ `<String>` - converted improper fraction string
* __Description:__ Returns a string representing the same fraction value as _fraction_, but as a simple fraction (no whole part) even if its value is larger than 1.
* __Usage Exaples:__

  ```js
  convertToImproper("4/33")
  ```
  => `"4/33"`

  ```js
  convertToImproper("1 1/3")
  ```
  => `"4/3" `

  ```js
  convertToImproper("4")
  ```
  => `"4"`

### evaluateFraction

__evaluateFraction__(_fraction_)
* __Arguments:__
  * _fraction:_ `<String>` - fraction string to evaluate
* __Result:__ `<Number>` - number representing the value of _fraction_
* __Description:__ Returns a number that represents the value of the given _fraction_ string interpreted as a fraction.
* __Usage Exaples:__

  ```js
  evaluateFraction("1 1/3")
  ```
  => `1.3333333333333333`

  ```js
  evaluateFraction("4/33")
  ```
  => `0.12121212121212122`

### simplifyFraction

__simplifyFraction__(_fraction_)
* __Arguments:__
  * _fraction:_ `<String>` - fraction string to simplify
* __Result:__ - `<String>` - simplified fraction
* __Description:__ Returns a string representing the simplified equivalent to the _fraction_ argument. The result will keep the input fraction type, that is proper arguments will return a proper fraction and improper arguments will return an improper fraction. If the numerator is a multiple of the denominator it will return an integer.
* __Usage Exaples:__

  ```js
  simplifyFraction("44/33")
  ```
  => `"4/3" `

  ```js
  simplifyFraction("1 22/44")
  ```
  => `"1 1/2" `

  ```js
  simplifyFraction("1 66/33")
  ```
  => `"3" `

### simplifiedFraction

__simplifiedFraction__(_fraction_)
* __Arguments:__
  * _fraction:_ `<String>` - fraction string to test
* __Result:__ `<Boolean>` - boolean to indicate whether _fraction_ is simplified
* __Description:__ Returns a boolean that tests whether _fraction_ represents a simplified fraction. So it performs the same computation as `simplifiedFraction(fraction) === fraction`. Mixed fractions are considered simplified if their fraction part cannot be simplified further.
* __Usage Exaples:__

  ```js
  simplifiedFraction("1 22/44")
  ```
  => `false`

  ```js
  simplifiedFraction("1 1/2")
  ```
  => `true`

### fractionEquals

__fractionEquals__(_fraction1_, _fraction2_)
* __Arguments:__
  * _fraction1:_ `<String>` - first fraction string to test
  * _fraction2:_ `<String>` - second fraction string to test
* __Result:__ `<Boolean>` - boolean indicating if the two fractions are equal
* __Description:__ Returns a boolean testing whether _fraction1_ and _fraction2_ represent equal fractions. It works by evauating the two fractions and comparing the results. So it performs the same computation as `evaluateFraction(fraction1) === evaluateFraction(fraction2)`.
* __Usage Exaples:__

  ```js
  fractionEquals("2/4", "1/2")
  ```
  => `true`

  ```js
  fractionEquals("1 2/4", "1 1/2")
  ```
  => `true`

### simplifiedFractionEquals

__simplifiedFractionEquals__(_fraction1_, _fraction2_)
  * _fraction1:_ `<String>` - first fraction string to test
  * _fraction2:_ `<String>` - second fraction string to test
* __Result:__ `<Boolean>` - boolean indicating if the two fractions are equal and simplified
* __Description:__ Returns a boolean testing whether _fraction1_ and _fraction2_ represent simplified equal fractions. It works by evauating the two fractions and comparing the results. So it performs the same computation as `simplifiedFraction(fraction1) && simplifiedFraction(fraction2) && fractionEquals(fraction1, fraction2)`.
* __Usage Exaples:__

  ```js
  simplifiedFractionEquals("2/4", "1/2")
  ```
  => `false`

  ```js
  simplifiedFractionEquals("1 2/4", "1 2/4")
  ```
  => `false`

  ```js
  simplifiedFractionEquals("1/2", "1/2")
  ```
  => `true`

### rationalEquals

__rationalEquals__(_number1_, _number2_)
* __Arguments:__
  * _number1:_ `<Number>` or `<String>` - first number to test
  * _number2:_ `<Number>` or `<String>` - second number to test
* __Result:__ `<Boolean>` - boolean indicating if the two numbers are equal
* __Description:__ Returns a boolean indicating whether the two numbers represent equal values. The number arguments could represent fraction strings, in which case they are first evaluated and then compared. The comparison is done with function [matchWithoutPrecision](#matchwithoutprecision).
* __Usage Exaples:__

  ```js
  rationalEquals("2/4", 1/2)
  ```
  => `true`

  ```js
  rationalEquals("2/4", 0.5)
  ```
  => `true`

## Division Strings

### getDividend

__getDividend__(_expression_)
* __Arguments:__
  * _expression:_ `<String>` - 
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


### getDivisor

__getDivisor__(_expression_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


### divEvaluate

__divEvaluate__(_expression_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


## Quantity Strings

### matchQuantNumber

__matchQuantNumber__(_quantity_, _value_, _precision_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


### matchQuantUnit

__matchQuantUnit__(_quantity_, _units..._)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


## Strings

### quote

__quote__(_string_)
* __Arguments:__
  * _string:_ `<String>` A string to quote
* __Result:__ `<String>` - Returns string, quoted. 
* __Description:__ Quote a given string. Embedded double-quotes are escaped by backslashes.
* __Usage Exaples:__

  ```js
  concat("How many ", quote(input), " dogs?") 
  ```
  => "How many "big" dogs?" when the student input is "big".

### compact

__compact__(_string_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


### equalsIgnoreCase

__equalsIgnoreCase__(_string1_, _string2_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


### replaceFirst

__replaceFirst__(_string_, _pattern_, _replacement_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


### replaceAll

__replaceAll__(_string_, _pattern_, _replacement_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


### regExMatch

__regExMatch__(_pattern_, _string_, _flags_)
* __Arguments:__
  * _pattern:_ `<String>` A regular expression
  * _string:_ `<String>` A string to test
  * _flags:_ `<String>` Case-insensitive letters for flags for regular expression patterns (__Optional__)
* __Result:__ `<Boolean>` - TRUE or FALSE. 
* __Description:__ Test whether a regular expression accepts a test string.

__Flags__

-   'i': CASE\_INSENSITIVE;
-   'm': MULTILINE;
-   'u': UNICODE\_CASE;
* __Usage Exaples:__

  ```js
  regExMatch("x|y", input, "i") 
  ```
  => true if the student input is "x", "X", "y", or "Y".

### rm1coeff

__rm1coeff__(_string_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


## Sets

### setMatches

__setMatches__(_string1_, _string2_, _delimiter_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


## Point Strings

### pointInRange

__pointInRange__(_point_, _x_, _y_, _xTolerance_, _yTolerance_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


### hasPoint

__hasPoint__(_list_, _point_)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


## Words

### plural

__plural__(_count_, _word_, _strip_, _add_)
* __Arguments:__
  * _count:_ `<Integer>` A value specifying whether or not to pluralize word. If count &lt; 2, return _word_, otherwise return the plural form of _word_.
  * _word:_ `<String>` A string 
  * _strip:_ `<String>` Characters to remove from the end of the word (__Optional__)
  * _add:_ `<String>` Characters to add to the end of the word (__Optional__)
* __Result:__ `<String>` - Singular or plural form of a word
* __Description:__ Under control of a given count, return the singular or plural form of a word. If the given count is greater than one, make the given word plural by adding an "s". If the given count is greater than one and a suffix to remove and add are specified, make the given word plural by removing a given suffix and appending a different one.
* __Usage Exaples:__

  ```js
  plural(2, "apple") 
  ```
  => "apples" as the plural form of "apple".

  ```js
  plural(2, "datum", "um", "a") 
  ```
  => "data" as the plural form of "datum".

## Value Lists

### first

__first__(_values..._)
* __Arguments:__
  * _values...:_ Arguments to evaluate. At least one argument is required; additional arguments are optional.
* __Result:__ evaluation of first argument in _values..._
* __Description:__ Evaluates arguments sequentially and => the evaluation of the last argument. This function can be used when you want to execute some other functions for their side effects but return an arbitrary value. 
* __Usage Exaples:__

  ```js
  last(assign("firstName", "fred"), input)
  ```
  assign the String value "fred" to variable firstName and return the student's input.

### last

__last__(_values..._)
* __Arguments:__
  * _values...:_ Arguments to evaluate. At least one argument is required; additional arguments are optional.
* __Result:__ evaluation of last argument in _values..._
* __Description:__ Evaluates arguments sequentially and => the evaluation of the last argument. This function can be used when you want to execute some other functions for their side effects but return an arbitrary value. 
* __Usage Exaples:__

  ```js
  last(assign("firstName", "fred"), input)
  ```
  assign the String value "fred" to variable firstName and return the student's input.

### chooseRandomly

__chooseRandomly__(_values..._)
* __Arguments:__
  * _values...:_ Values from which to choose. At least one argument is required; additional arguments are optional.
* __Result:__ The randomly chosen value.
* __Description:__ Choose one of two or more argument values at random. Values can be strings, numbers, variables, etc.
* __Usage Exaples:__

  ```js
  chooseRandomly("x", "y", "z")
  ```
  => "x", "y", or "z".

### firstNonNull

__firstNonNull__(_values..._)
* __Arguments:__
  * _values...:_ Values to search. At least one argument is required; additional arguments are optional.
* __Result:__ The left-most non-null argument value. If all values are null, null is returned.
* __Description:__ Search one or more argument values for the first non-null value.
* __Usage Exaples:__

  ```js
  firstNonNull(x, y, 0)
  ```
  => 5 if the variable "y" is set to 5 and the variable "x" has no value set.

### valueOrZero

__valueOrZero__(_values..._)
* __Arguments:__
* __Result:__ 
* __Description:__ 
* __Usage Exaples:__

  ```js
  ```
  =>


### hasValue

__hasValue__(_values..._)
* __Arguments:__
  * _values...:_ Variables to check. At least one argument is required; additional arguments are optional.
* __Result:__ `<Boolean>` - TRUE or FALSE
* __Description:__ Check if all arguments have a value set (are non-null).
* __Usage Exaples:__

  ```js
  hasValue(link1.input, link3.input) 
  ```
  => true if the student has entered input for both link1 and link3.

## Value Tests

### equals

__equals__(_value_, _values..._)
* __Arguments:__
  * _value:_ `<String>` or `<Number>`
  * _values...:_ `<String>` or `<Number>` Values to compare. At least one argument is required; additional arguments are optional.
* __Result:__ `<Boolean>` - TRUE or FALSE
* __Description:__ Check if two or more values are equal. 
* __Usage Exaples:__

  ```js
  equals(0, x, input)
  ```
  => false if the variable "x" is set to 0 but the student input is 1.

  ```js
  equals("addition", input)
  ```
  => true if the student input is "addition".

### memberOf

__memberOf__(_value_, _values..._)
* __Arguments:__
  * _value:_ Value to check.
  * _values...:_ Values to compare against the first argument. At least one argument is required; additional arguments are optional.
* __Result:__ `<Boolean>` - TRUE or FALSE
* __Description:__ Check if the first argument _value_ is equal to any of the other arguments.
* __Usage Exaples:__

  ```js
  memberOf(input, x, y, z) 
  ```
  => true if the student input is "x", "y", or "z".



### Math and String functions
CTAT supports basic Math and String functions commonly defined in Java and JavaScript. Properties and constants, such as `Math.PI`, are not generally supported, though some may work in JavaScript. For convenience, links to the Java documentation are provided below:
-   <a href="http://docs.oracle.com/javase/7/docs/api/java/lang/Math.html" class="ext-link"><span class="icon"> </span>java.lang.Math</a>
-   <a href="http://docs.oracle.com/javase/7/docs/api/java/lang/String.html" class="ext-link"><span class="icon"> </span>java.lang.String</a>
* __Usage Exaples:__
  ```js
  equals(input, Math.sqrt(value1)) 
  ```
  => true if the student input is "5" and value1 is 25.

  ```js
  String.toLowerCase(input) 
  ```
  => "e" if the student input is "E".

[[Back to top|Arithmetic Expressions]]

**[[Next >> Logic Expressions|Logic Expressions]]**
