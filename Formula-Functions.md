CTAT defines functions that can be used in JS formulas to match student input and customize hint and error messages in example-tracing tutors. These formulas can be used in the CTAT link editor. The functions can also be used on the right-hand side of Nools rules.

For more information on how to use functions in example-tracing tutors, see [[Generalizing an example-tracing tutor with formulas|using-formulas]]. Below are the functions provided by CTAT. Many of the functions below return `null` if any of their arguments are not proper values for the function.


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
  * [rm1coeff](#rm1coeff)
- [Sets](#sets)
  * [setMatches](#setmatches)
- [Point Strings](#point-strings)
  * [pointInRange](#pointinrange)
  * [hasPoint](#haspoint)
- [Words](#words)
  * [plural](#plural)
- [Value Lists](#value-lists)
  * [chooseRandomly](#chooserandomly)
  * [firstNonNull](#firstnonnull)
  * [valueOrZero](#valueorzero)
  * [hasValue](#hasvalue)
  * [equals](#equals)
  * [memberOf](#memberof)
- [String, Number, and Math functions](#string-number-and-math-functions)


## Numbers

These functions perform additional usual operations or tests on numbers. They usually can take either numbers or numeric strings as arguments and return numbers or booleans.

- [sum](#sum)
- [mod](#mod)
- [isFactor](#isfactor)
- [isMultiple](#ismultiple)
- [isUnit](#isunit)
- [isAny](#isany)
- [gcf](#gcf)
- [lcm](#lcm)
- [inRange](#inrange)
- [integerInRange](#integerinrange)

### sum

__sum__(_numbers_...)
- __Arguments:__
  * _numbers...:_ `<Number>` or `<String>` - values to add, either as numbers or as strings; at least one argument is required; additional arguments are optional
- __Result:__ `<Number>` - the sum of all arguments
- __Description:__ Adds two or more values and returns the result.
- __Usage Exaples:__

  ```js
  sum("4", 6)
  ```
  => `10`

### mod

__mod__(_number1_, _number2_)
- __Arguments:__
  * _number1:_ `<Number>` or `<String>` - dividend; if not an integer, will be converted to integer by rounding
  * _number2:_ `<Number>` or `<String>` - divisor (i.e. modulus); if not an integer, will be converted to integer by rounding
- __Result:__ `<Number>` - the remainder of _number1_ divided by _number2_
- __Description:__ Returns the remainder of _number1_ divided by _number2_, after rounding them to integers. Similar to remainder function.
- __Usage Exaples:__

  ```js
  mod("9.99", 4)
  ```
  => `2`

### isFactor

__isFactor__(_number1_, _number2_)
- __Arguments:__
  * _number1:_ `<Number>` or `<String>` - factor
  * _number2:_ `<Number>` or `<String>` - whole
- __Result:__ `<Boolean>` - a boolean value indicating whether _number1_ is a factor of _number2_
- __Description:__ Returns a boolean value that tests whether _number1_ is a factor of _number2_, that is whether `number2 % number1 == 0`.
- __Usage Exaples:__

  ```js
  isFactor("5.1", 10.2)
  ```
  => `true`

### isMultiple

__isMultiple__(_number1_, _number2_)
- __Arguments:__
  * _number1:_ `<Number>` or `<String>` - whole
  * _number2:_ `<Number>` or `<String>` - factor
- __Result:__ `<Boolean>` - a boolean value indicating whether _number1_ is a multiple of _number2_
- __Description:__ Returns a boolean value that tests whether _number1_ is a multiple of _number2_, that is whether `number1 % number2 == 0`.
- __Usage Exaples:__

  ```js
  isMultiple("10.2", 5.1)
  ```
  => `true`

### isUnit

__isUnit__(_number_)
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
- __Result:__ `<Boolean>` - a boolean value indicating whether _number_ is equal to 1
- __Description:__ Returns a boolean value that tests whether _number_ is equal to 1.
- __Usage Exaples:__

  ```js
  isUnit("1.0")
  ```
  => `true`

### isAny

__isAny__(_number1_, _number2_)
- __Arguments:__
  * _number1:_ `<Number>` or `<String>` - first number
  * _number2:_ `<Number>` or `<String>` - second number
- __Result:__ `<Boolean>` - a boolean value indicating whether _number1_ is either a factor or a multiple of _number2_, or is a unit
- __Description:__ Returns a boolean value that tests whether _number1_ is either a factor or a multiple of _number2_, or is a unit. So it performs `isFactor(number1, number2) || isMultiple(number1, number2) || isUnit(number1)`.
- __Usage Exaples:__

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
- __Arguments:__
  * _number1:_ `<Number>` or `<String>` - first number
  * _number2:_ `<Number>` or `<String>` - second number
- __Result:__ `<Number>` - the the greatest common factor of _number1_ and _number2_
- __Description:__ Returns the largest number that divides evenly into both _number1_ and _number2_. 

  ```js
  gcf(12, 8)
  ```
  => `4`

### lcm

__lcm__(_number1_, _number2_)
- __Arguments:__
  * _number1:_ `<Number>` or `<String>` - first number
  * _number2:_ `<Number>` or `<String>` - second number
- __Result:__ `<Number>` - the least common multiple of _number1_ and _number2_
- __Description:__ Returns the smallest number that is a multiple of both _number1_ and _number2_. 
- __Usage Exaples:__

  ```js
  lcm(6, 4)
  ```
  => `12`

### inRange

__inRange__(_number_, _floor = -Infinity_, _ceiling = Infinity_)
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _floor:_ `<Number>` or `<String>` - low end of the range
  * _ceiling:_ `<Number>` or `<String>` - high end of the range
- __Result:__ `<Boolean>` - boolean indicating if the _number_ is in the given range
- __Description:__ Checks whether a number is within the range specified by the arguments, inclusive. Returns `false` if _number_ is null. Returns `true` if _number_ is greater than or equal to _floor_ and _number_ is less than or equal to _ceiling_.
- __Usage Exaples:__

  ```js
  inRange(10, 0, 9.5) 
  ```
  => `false`

### integerInRange

__integerInRange__(_number_, _floor = -Infinity_, _ceiling = Infinity_)
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test; will be rounded to integer
  * _floor:_ `<Number>` or `<String>` - low end of the range; will be rounded to integer
  * _ceiling:_ `<Number>` or `<String>` - high end of the range; will be rounded to integer
- __Result:__ `<Boolean>` - boolean indicating if the _number_ is in the given integer range
- __Description:__ Checks whether an integer is within the range specified by the arguments, inclusive. Returns `false` if _number_ is null. Returns `true` if _number_ is greater than or equal to _floor_ and _number_ is less than or equal to _ceiling_, after rounding all arguments to integers.
- __Usage Exaples:__

  ```js
  integerInRange(10, 0, 9.5) 
  ```
  => `true`


## Number String Formatting

These functions generate strings representing numbers in specific formats.

- [fmtDecimal](#fmtdecimal)
- [fmtNormal](#fmtnormal)
- [fmtDollar](#fmtdollar)

### fmtDecimal

__fmtDecimal__(_number_, _precision = 2_)
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to format
  * _precision:_ `<Number>` or `<String>` - number (integer) of decimal places (optional, defaults to `2`)
- __Result:__ `<String>` - formatted number string
- __Description:__ Returns a string representing a decimal number with the given precision. If precision is zero, omits the decimal point (i.e., rounds to integer). Precision defaults to 2.
- __Usage Exaples:__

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
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to format
  * _precision:_ `<Number>` or `<String>` - number (integer) of significant digits (optional, defaults to `6`)
- __Result:__ `<String>` - formatted number string
- __Description:__ Returns a string representing a number formatted as a calculator would: as an integer if no fractional part; else with up to 6 decimals, but no trailing zeros.
- __Usage Exaples:__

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
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to format
  * _flags:_ `<String>` - "i" or "d", or both (optional, defaults to none)
- __Result:__ `<String>` - formatted number string
- __Description:__ Returns a string representing a decimal number with 2 digits to the right of the decimal. If the _flags_ argument contains an "i", then the string only has the integer dollar amount without the trailing ".00". If _flags_ contains a "d", then the string is prefixed with a dollar sign.
- __Usage Exaples:__

  ```js
  concat("You entered ", fmtDollar("11.015"), ".") 
  ```
  => `"You entered 11.02."`

  ```js
  concat("You entered ", fmtDollar("3", "d"), ".") 
  ```
  => `"You entered $3.00."`


## Number String Tests

These functions test whether their arguments represent numbers of specific formats or are equal to specific values.

- [dollarEquals](#dollarequals)
- [matchWithoutPrecision](#matchwithoutprecision)
- [matchWithPrecision](#matchwithprecision)
- [constantsConform](#constantsconform)
- [constantsDollar](#constantsdollar)

### dollarEquals

__dollarEquals__(_number_, _values..._)
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _values...:_ `<Number>...`  or `<String>...` - numeric values to test against
- __Result:__ `<Boolean>` - a boolean indicating whether the given _number_ is equal to any of the _values..._
- __Description:__ Returns a boolean which indicates if the given _number_ formatted as a dollar amount is equal to any of the _values..._ formatted as dollar amounts.
- __Usage Exaples:__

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
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _value:_ `<Number>` or `<String>` - numeric value to match against
- __Result:__ `<Boolean>` - boolean indicating if number matches value
- __Description:__ Returns a boolean indicating if _number_ matches _value_; if _number_ is more precise than _value_, it will be rounded before it is compared to _value_.
- __Usage Exaples:__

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
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _value:_ `<Number>` or `<String>` - numeric value to match against
- __Result:__ `<Boolean>` - boolean indicating if number matches value
- __Description:__ Returns a boolean indicating if _number_ matches _value_ numerically and also has the same precision.
- __Usage Exaples:__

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
- __Arguments:__
  * _expression:_ `<String>` - arithmetic expression
  * _patterns...:_ `<String>` - regular expressions; At least one pattern is required; additional patterns are optional.
- __Result:__ `<Boolean>` - boolean indicating if each number in the _expression_ matches at least one of the _patterns..._
- __Description:__ Returns a boolean indicating if the numbers in the _expression_ conform to one or more of the _patterns..._. This can be used, e.g., to verify that all the numeric values in an equation are either integers or dollar amounts ("d.dd").
- __Usage Exaples:__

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
- __Arguments:__
  * _expression:_ `<String>`  - arithmetic expression
- __Result:__ `<Boolean>` - boolean indicating if numbers are either integers or dollar amounts
- __Description:__ Returns a boolean indicating if each number in _expression_ is either an integer or a dollars-and-cents ("d.dd") value.
- __Usage Exaples:__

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

These functions test input strings for formats representing constants or variables.

- [isInteger](#isinteger)
- [isNumber](#isnumber)
- [isVar](#isvar)

### isInteger

__isInteger__(number, _stringOk = true_)
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _stringOk:_ `<Boolean>` - option to accept strings (defaults to `true`)
- __Result:__ `<Boolean>` - boolean indicating if _number_ is an integer
- __Description:__ Returns a boolean that indicates if _number_ can be interpreted as an integer. _stringOk_ is an option to accept a numberic string as argument (defaults to `true`).
- __Usage Exaples:__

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
- __Arguments:__
  * _number:_ `<Number>` or `<String>` - number to test
  * _stringOk:_ `<Boolean>` - option to accept strings (defaults to `true`)
- __Result:__ `<Boolean>` - boolean indicating if _number_ is a number
- __Description:__ Returns a boolean that indicates if _number_ can be interpreted as a number. _stringOk_ is an option to accept a numberic string as argument (defaults to `true`).
- __Usage Exaples:__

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
- __Arguments:__
  * _string:_ `<String>` - string to test
- __Result:__ `<Boolean>` - boolean indicating if _string_ is a variable
- __Description:__ Returns a boolean that indicates if _string_ can be interpreted as a single letter variable. The string can be padded with spaces.
- __Usage Exaples:__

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

These functions perform operations and tests on strings representing simple and mixed fractions.

- [makeFraction](#makefraction)
- [getSign](#getsign)
- [getWhole](#getwhole)
- [getNumerator](#getnumerator)
- [getDenominator](#getdenominator)
- [convertToMixed](#converttomixed)
- [convertToImproper](#converttoimproper)
- [evaluateFraction](#evaluatefraction)
- [simplifyFraction](#simplifyfraction)
- [simplifiedFraction](#simplifiedfraction)
- [fractionEquals](#fractionequals)
- [simplifiedFractionEquals](#simplifiedfractionequals)
- [rationalEquals](#rationalequals)

### makeFraction

__makeFraction__(_sign = ""_, _whole = 0_, _numerator_, _denominator = 1_)
- __Arguments:__
  * _sign:_ `<String>` - a sign string (one of `"+"`, `"-"`, `""`)
  * _whole:_ `<Number>` or `<String>` - the whole (integer) part of a mixed fraction
  * _numerator:_ `<Number>` or `<String>` - the numerator
  * _denominator:_ `<Number>` or `<String>` - the denominator
- __Result:__ `<String>` a string representing a fraction with the given components
- __Description:__ Returns a string which represents the fraction composed of the given arguments. _sign_, _whole_, and _denominator_ are optional and default to `""`, `0`, and `1` respectively. _denominator_ can be missing only if _whole_ is also missing. So if only two numbers are provided, they are interpreted as numerator and denominator.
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
- __Arguments:__
  * _fraction:_ `<String>` - fraction string formatted as "nnn/ddd" or "iii nnn/ddd"
- __Result:__ `<String>` - the sign string
- __Description:__ Returns a string representing the sign of _fraction_, which is expected to represent a simple fraction ("nnn/ddd") or a mixed fraction ("iii nnn/ddd"). Returns an empty string if the sign is missing, or `null` if the argument is not a valid fraction representation.
- __Usage Exaples:__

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
- __Arguments:__
  * _fraction:_ `<String>` - fraction string formatted as "nnn/ddd" or "iii nnn/ddd"
- __Result:__ `<String>` - the whole string
- __Description:__ Returns a string representing the whole part of _fraction_, which is expected to represent a simple fraction ("nnn/ddd") or a mixed fraction ("iii nnn/ddd"). Returns `"0"` if _fraction_ is a simple fraction, or `null` if the argument is not a valid fraction representation.
- __Usage Exaples:__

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
- __Arguments:__
  * _fraction:_ `<String>` - fraction string formatted as "nnn/ddd" or "iii nnn/ddd"
- __Result:__ `<String>` - the numerator string
- __Description:__ Returns a string representing the numerator of _fraction_, which is expected to represent a simple fraction ("nnn/ddd") or a mixed fraction ("iii nnn/ddd"). Returns `null` if the argument is not a valid fraction representation.
- __Usage Exaples:__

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
- __Arguments:__
  * _fraction:_ `<String>` - fraction string formatted as "nnn/ddd" or "iii nnn/ddd"
- __Result:__ `<String>` - the denominator string
- __Description:__ Returns a string representing the denominator of _fraction_, which is expected to represent a simple fraction ("nnn/ddd") or a mixed fraction ("iii nnn/ddd"). Returns `null` if the argument is not a valid fraction representation.
- __Usage Exaples:__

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
- __Arguments:__
  * _fraction:_ `<String>` - fraction string to convert
- __Result:__ `<String>` - converted mixed fraction string
- __Description:__ Returns a string representing the same fraction value as _fraction_, but as a mixed fraction in case its value is larger than 1.
- __Usage Exaples:__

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
- __Arguments:__
  * _fraction:_ `<String>` - fraction string to convert
- __Result:__ `<String>` - converted improper fraction string
- __Description:__ Returns a string representing the same fraction value as _fraction_, but as a simple fraction (no whole part) even if its value is larger than 1.
- __Usage Exaples:__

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
- __Arguments:__
  * _fraction:_ `<String>` - fraction string to evaluate
- __Result:__ `<Number>` - number representing the value of _fraction_
- __Description:__ Returns a number that represents the value of the given _fraction_ string interpreted as a fraction.
- __Usage Exaples:__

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
- __Arguments:__
  * _fraction:_ `<String>` - fraction string to simplify
- __Result:__ - `<String>` - simplified fraction
- __Description:__ Returns a string representing the simplified equivalent to the _fraction_ argument. The result will keep the input fraction type, that is proper arguments will return a proper fraction and improper arguments will return an improper fraction. If the numerator is a multiple of the denominator it will return an integer.
- __Usage Exaples:__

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
- __Arguments:__
  * _fraction:_ `<String>` - fraction string to test
- __Result:__ `<Boolean>` - boolean to indicate whether _fraction_ is simplified
- __Description:__ Returns a boolean that tests whether _fraction_ represents a simplified fraction. So it performs the same computation as `simplifiedFraction(fraction) === fraction`. Mixed fractions are considered simplified if their fraction part cannot be simplified further.
- __Usage Exaples:__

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
- __Arguments:__
  * _fraction1:_ `<String>` - first fraction string to test
  * _fraction2:_ `<String>` - second fraction string to test
- __Result:__ `<Boolean>` - boolean indicating if the two fractions are equal
- __Description:__ Returns a boolean testing whether _fraction1_ and _fraction2_ represent equal fractions. It works by evauating the two fractions and comparing the results. So it performs the same computation as `evaluateFraction(fraction1) === evaluateFraction(fraction2)`.
- __Usage Exaples:__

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
- __Result:__ `<Boolean>` - boolean indicating if the two fractions are equal and simplified
- __Description:__ Returns a boolean testing whether _fraction1_ and _fraction2_ represent simplified equal fractions. It works by evauating the two fractions and comparing the results. So it performs the same computation as `simplifiedFraction(fraction1) && simplifiedFraction(fraction2) && fractionEquals(fraction1, fraction2)`.
- __Usage Exaples:__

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
- __Arguments:__
  * _number1:_ `<Number>` or `<String>` - first number to test
  * _number2:_ `<Number>` or `<String>` - second number to test
- __Result:__ `<Boolean>` - boolean indicating if the two numbers are equal
- __Description:__ Returns a boolean indicating whether the two numbers represent equal values. The number arguments could represent fraction strings, in which case they are first evaluated and then compared. The comparison is done with function [matchWithoutPrecision](#matchwithoutprecision).
- __Usage Exaples:__

  ```js
  rationalEquals("2/4", 1/2)
  ```
  => `true`

  ```js
  rationalEquals("2/4", 0.5)
  ```
  => `true`


## Division Strings

These functions work with expression strings that represent a division.

- [getDividend](#getdividend)
- [getDivisor](#getdivisor)
- [divEvaluate](#divevaluate)

### getDividend

__getDividend__(_expression_)
- __Arguments:__
  * _expression:_ `<String>` - expression string representing a division
- __Result:__ `<String>` - dividend of the expression
- __Description:__ If the _expression_ is a string representing a division between two numbers, it returns the dividend of that division operation. The difference between this function and [getNumerator](#getnumerator) is that the two numbers can be any valid numbers, not just integers as in a fraction. If the _expression_ does not represent a division of two numbers, it returns `null`.
- __Usage Exaples:__

  ```js
  getDividend("4/5")
  ```
  => `"4"`

  ```js
  getDividend("4.5/5")
  ```
  => `"4.5"`

  ```js
  getDividend("4.5/5e+2")
  ```
  => `"4.5"`

  ```js
  getDividend("4.5")
  ```
  => `null`

### getDivisor

__getDivisor__(_expression_)
- __Arguments:__
  * _expression:_ `<String>` - expression string representing a division
- __Result:__ `<String>` - divisor of the expression
- __Description:__ If the _expression_ is a string representing a division between two numbers, it returns the divisor of that division operation. The difference between this function and [getDenominator](#getdenominator) is that the two numbers can be any valid numbers, not just integers as in a fraction. If the _expression_ does not represent a division of two numbers, it returns `null`.
- __Usage Exaples:__

  ```js
  getDividend("4/5")
  ```
  => `"5"`

  ```js
  getDividend("4.5/5")
  ```
  => `"5"`

  ```js
  getDividend("4.5/5e+2")
  ```
  => `"5e+2"`

  ```js
  getDividend("5e+2")
  ```
  => `null`

### divEvaluate

__divEvaluate__(_expression_)
- __Arguments:__
  * _expression:_ `<String>` - expression string representing a division
- __Result:__ `<Number>` - number representing the result of the division in _expression_
- __Description:__ If the _expression_ is a string representing a division between two numbers, it returns the result of that division operation. The difference between this function and [evaluateFraction](#evaluatefraction) is that the two numbers can be any valid numbers, not just integers as in a fraction. If the _expression_ does not represent a division of two numbers, it returns `null`.
- __Usage Exaples:__

  ```js
  divEvaluate("4/5")
  ```
  => `0.8`

  ```js
  divEvaluate("4.5/5e+2")
  ```
  => `0.008`

  ```js
  divEvaluate("5e+2")
  ```
  => `null`


## Quantity Strings

These functions deal with strings representing quantities, that is they are values followed by units.

- [matchQuantNumber](#matchquantnumber)
- [matchQuantUnit](#matchquantunit)

### matchQuantNumber

__matchQuantNumber__(_quantity_, _value_, _precision_)
- __Arguments:__
  * _quantity:_ `<Number>` or `<String>` - number or string representing a quantity, possibly having a unit
  * _value:_ `<Number>` - target value to match
  * _precision:_ `<Number>` - match precision
- __Result:__ `<Boolean>` - boolean testing whether the _quantity_ number is in the range _value_ ± _precision_
- __Description:__ The _quantity_ argument can be a number or a string representing a number alone or followed by a unit. Returns a boolean indicating whether the number prefix in _quantity_ is in the range _value_ ± _precision_.
- __Usage Exaples:__

  ```js
  matchQuantNumber("3.5l", 3, 0.5)
  ```
  => `true`

  ```js
  matchQuantNumber("3.5m3", 3.2, 0.2)
  ```
  => `false`

### matchQuantUnit

__matchQuantUnit__(_quantity_, _units..._)
- __Arguments:__
  * _quantity:_ `<Number>` or `<String>` - number or string representing a quantity, possibly having a unit
  * _units...:_ `<String>...` - unit strings to compare against
- __Result:__ `<Boolean>` - boolean testing whether the unit part of _quantity_ matches any of the given _units..._
- __Description:__ The _quantity_ argument can be a number or a string representing a number alone or followed by a unit. Returns a boolean indicating whether the unit suffix in _quantity_ matches any of the unit strings given by _units..._. If the unit part is missing it will return `false`.
- __Usage Exaples:__

  ```js
  matchQuantUnit(3.5, "l", "m3")
  ```
  => `false`

  ```js
  matchQuantUnit("3.5l", "l", "m3")
  ```
  => `true`

  ```js
  matchQuantUnit("3.5m3", "l", "m3")
  ```
  => `true`


## Strings

These are some generic functions on strings.

- [quote](#quote)
- [compact](#compact)
- [equalsIgnoreCase](#equalsignorecase)
- [rm1coeff](#rm1coeff)

### quote

__quote__(_string_)
- __Arguments:__
  * _string:_ `<String>` - string to quote
- __Result:__ `<String>` - quoted _string_ 
- __Description:__ Returns the given _string_ embedded in double quotes (which show escaped by backslashes).
- __Usage Exaples:__

  ```js
  concat("How many ", quote(big), " dogs?") 
  ```
  => `"How many \"big\" dogs?"`

### compact

__compact__(_string_)
- __Arguments:__
  * _string:_ `<String>` - string to compact
- __Result:__ `<String>` - compacted _string_
- __Description:__ Returns a string resulted from the given _string_ with all space characters removed.
- __Usage Exaples:__

  ```js
  compact("How many \"big\" dogs?")
  ```
  => `"Howmany\"big\"dogs?"`


### equalsIgnoreCase

__equalsIgnoreCase__(_string1_, _string2_)
- __Arguments:__
  * _string1:_ `<String>` - first string to compare
  * _string2:_ `<String>` - second string to compare
- __Result:__ `<Boolean>` - boolean indicating whether the two strings are the same
- __Description:__ Returns a boolean that indicates whether the given strings are equal after being brought to the same case. So the comparison is case-insensitive.
- __Usage Exaples:__

  ```js
  equalsIgnoreCase("string", "String")
  ```
  => `true`

### rm1coeff

__rm1coeff__(_string_)
- __Arguments:__
  * _string:_ `<String>` - string to change
- __Result:__ `<String>` - string with coefficients of `1` removed
- __Description:__ Returns a string that results by removing coefficients of `1` in front of single letter variables in the given _string_.
- __Usage Exaples:__

  ```js
  rm1coeff("1x + 1y")
  ```
  => `"x + y"`

  ```js
  rm1coeff("3 + 1x")
  ```
  => `"3 + x"`


## Sets

These functions perform operations on strings representing sets of values separated by a delimiter.

- [setMatches](#setmatches)

### setMatches

__setMatches__(_string1_, _string2_, _delimiter = ";"_)
- __Arguments:__
  * _string1:_ `<String>` - first string set
  * _string2:_ `<String>` - second string set
  * _delimiter:_`<String>` - delimiter between items in the string sets (optional, defaults to `";"`)
- __Result:__ `<Boolean>` - boolean indicating if the two sets are equal
- __Description:__ If the two strings _string1_ and _string2_ represent set of items separated by _delimiter_, returns a boolean indicating if the two sets contain the same items.
- __Usage Exaples:__

  ```js
  setMatches("a,b,c", "c,b,a", ",")
  ```
  => `true`

  ```js
  setMatches("a,b,c", "a,b", ",")
  ```
  => `false`


## Point Strings

These functions work with strings or objects that represent 2-dimensional points.

- [pointInRange](#pointinrange)
- [hasPoint](#haspoint)

### pointInRange

__pointInRange__(_point_, _x_, _y_, _xTolerance_, _yTolerance_) -or-  
__pointInRange__(_point_, _point2_, _xTolerance_, _yTolerance_)
- __Arguments:__
  * _point:_ `<String>` - string representing a point
  * _x:_ `<Number>` - target _x_ coordinate
  * _y:_ `<Number>` - target _y_ coordinate
  * _point2:_ `<String>` - string representing target point
  * _xTolerance:_ `<Number>` - target _x_ tolerance
  * _yTolerance:_ `<Number>` - target _y_ tolerance
- __Result:__ `<Boolean>` - boolean indicating if _point_ is close to _point2_ or {"x": _x_, "y": _y_} with the given tolerance
- __Description:__ _point_ is interpreted as a string of the form {"x": _xvalue_, "y": _yvalue_}. The target point can be given either as two separate coordinates _x_ and _y_ or as a second _point2_ in the same format. Returns a boolean indicating whether the distance between the respective coordinates of the two points are withing the limits given by the respective tolerances. 
- __Usage Exaples:__

  ```js
  pointInRange("{\"x\": 3.5, \"y\": 5.4}", 3, 5, 0.5, 0.5)
  ```
  => `true`

  ```js
  pointInRange("{\"x\": 3.5, \"y\": 5.4}", "{\"x\": 3, \"y\": 5}", 0.5, 0.5)
  ```
  => `true`

### hasPoint

__hasPoint__(_list_, _point_)
- __Arguments:__
  * _list:_ `<Array>` - list of points
  * _point:_ `<Object>` - object representing a point
- __Result:__ `<Boolean>` - boolean indicating if the given _list_ contains the given _point_
- __Description:__ _point_ is interpreted as an object with properties 'x' and 'y'. _list_ is an array of points in the same representation. Returns a boolean indicating whether the given _list_ contains any point with the same coordinates as _point_.
- __Usage Exaples:__

  ```js
  hasPoint([{x: 1, y: 2}, {x: 3, y: 4}], {x: 3, y: 4})
  ```
  => `true`

  ```js
  hasPoint([{x: 1, y: 2}, {x: 3, y: 4}], {x: 4, y: 5})
  ```
  => `false`


## Words

These functions work on strings representing language words.

- [plural](#plural)

### plural

__plural__(_count_, _word_, _strip_ = "", _add = ""_)
- __Arguments:__
  * _count:_ `<Integer>` - value specifying whether or not to pluralize word
  * _word:_ `<String>` - word string 
  * _strip:_ `<String>` - characters to remove from the end of the word (optional, defaults to "")
  * _add:_ `<String>` Characters to add to the end of the word (optional, defaults to "")
- __Result:__ `<String>` - singular or plural form of _word_
- __Description:__ Under control of a given _count_, return the singular or plural form of _word_. If the given _count_ is greater than 1, make the given _word_ plural by adding an "s". If the given _count_ is greater than 1 and suffixes to remove and add are specified (_strip_ and _add_), make the given _word_ plural by removing _strip_ and appending _add_.
- __Usage Exaples:__

  ```js
  plural(2, "apple") 
  ```
  => `"apples"`

  ```js
  plural(2, "datum", "um", "a") 
  ```
  => `"data"`


## Value Lists 

These functions perform operations on lists of general values.

- [chooseRandomly](#chooserandomly)
- [firstNonNull](#firstnonnull)
- [valueOrZero](#valueorzero)
- [hasValue](#hasvalue)
- [equals](#equals)
- [memberOf](#memberof)

### chooseRandomly

__chooseRandomly__(_values..._)
- __Arguments:__
  * _values...:_ `<Any>` - values from which to choose; at least one argument is required; additional arguments are optional
- __Result:__ `<Any>` - the randomly chosen value
- __Description:__ Returns one of two or more argument values chosen at random. Values can be strings, numbers, variables, etc.
- __Usage Exaples:__

  ```js
  chooseRandomly("x", "y", "z")
  ```
  => `"y"`

### firstNonNull

__firstNonNull__(_values..._)
- __Arguments:__
  * _values...:_ `<Any>` - values to search; at least one argument is required; additional arguments are optional
- __Result:__ `<Any>` - the left-most non-null argument value
- __Description:__ Returns the first of the argument values which is non-`null`. If all values are `null` or `undefined`, `null` is returned.
- __Usage Exaples:__

  ```js
  firstNonNull(undefined, "5", 0)
  ```
  => `"5"`

### valueOrZero

__valueOrZero__(_values..._)
  * _values...:_ `<Any>` - values to search; at least one argument is required; additional arguments are optional
- __Result:__ `<Any>` - the left-most non-null argument value
- __Description:__ Returns the first of the argument values which is non-`null`. If all values are `null` or `undefined`, `0` is returned.
- __Usage Exaples:__

  ```js
  valueOrZero(null, 5)
  ```
  => `5`

  ```js
  valueOrZero(null, undefined)
  ```
  => `0`

### hasValue

__hasValue__(_values..._)
- __Arguments:__
  * _values...:_ `<Any>` - values to check; At least one argument is required; additional arguments are optional
- __Result:__ `<Boolean>` - boolean indicating if all values are non-`null`
- __Description:__ Returns a boolean testing whether all arguments have a value set (are non-null).
- __Usage Exaples:__

  ```js
  hasValue("1", "2") 
  ```
  => `true`

  ```js
  hasValue("1", undefined) 
  ```
  => `false`

### equals

__equals__(_value_, _values..._)
- __Arguments:__
  * _value:_ `<String>` or `<Number>`- value to check
  * _values...:_ `<String>...` or `<Number>...` - values to compare against
- __Result:__ `<Boolean>` - boolean indicating if _value_ is equal to all of _values..._
- __Description:__ Returns a boolean testing whether _value_ is equal to all of the items in _values..._. If _value_ is a number or a string representing a number, the items in _values..._ are also interpreted as numbers.
- __Usage Exaples:__

  ```js
  equals(0, "0")
  ```
  => `true`

  ```js
  equals(0, "0", 1)
  ```
  => `false`

  ```js
  equals("addition", "addition")
  ```
  => `true`

### memberOf

__memberOf__(_value_, _values..._)
- __Arguments:__
  * _value:_ `<String>` or `<Number>`- value to check
  * _values...:_ `<String>...` or `<Number>...` - values to compare against
- __Result:__ `<Boolean>` - boolean indicating if _value_ is equal to any of _values..._
- __Description:__ Returns a boolean testing whether _value_ is equal to any of the items in _values..._. If _value_ is a number or a string representing a number, the items in _values..._ are also interpreted as numbers.
- __Usage Exaples:__

  ```js
  memberOf(0, "0", 1) 
  ```
  => `true`

  ```js
  memberOf(2, "0", 1)
  ```
  => `false`


### String, Number, and Math functions

CTAT supports directly all constants and functions defined in Javascript in classes String, Number, and Math. For a reference of these functions see links below:

[W3Schools JS String Reference](https://www.w3schools.com/JS/js_string_reference.asp)  
[W3Schools JS Number Reference](https://www.w3schools.com/JS/js_number_reference.asp)  
[W3Schools JS Math Reference](https://www.w3schools.com/JS/js_math_reference.asp)  

[MDN String Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
[MDN Number Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)  
[MDN Math Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math)     

- __Usage Examples:__

  ```js
  equals("5", sqrt(25)) 
  ```
  => `true`

  ```js
  toLowerCase("E") 
  ```
  => `"e"`

[[Back to top|Formula Functions]]

__[[Next >> Arithmetic Expressions|Arithmetic Expressions]]__
