CTAT also comes with a module that allows manipulation of propositional logic expressions. Similarly to the algebra expressions module, this module consists of a grammar and a library of functions for parsing, generating, evaluating, searching, testing, comparing, and performing various transformations on logic expressions. 


## Index

- [Logic Language](#logic-language)
  * [Operator precedence and associativity](#operator-precedence-and-associativity)
  * [Language/parser options](#languageparser-options)
- [Transformation Rules](#transformation-rules)
  * [Transformation Rules Index](#transformation-rules-index)
  * [truthValues](#truthvalues)
  * [domination](#domination)
  * [complement](#complement)
  * [identity](#identity)
  * [idempotence](#idempotence)
  * [absorption](#absorption)
  * [inverseAbsorption](#inverseabsorption)
  * [commutativity](#commutativity)
  * [associativity](#associativity)
  * [distributivity](#distributivity)
  * [deMorgan](#demorgan)
  * [doubleNegation](#doublenegation)
  * [negativeConjunction](#negativeconjunction)
  * [negativeDisjunction](#negativedisjunction)
  * [implication](#implication)
  * [negativeImplication](#negativeimplication)
  * [negativeImplicationToImplication](#negativeimplicationtoimplication)
  * [biimplication](#biimplication)
  * [biimplicationToImplication](#biimplicationtoimplication)
  * [exclusiveDisjunction](#exclusivedisjunction)
  * [exclusiveDisjunctionToImplication](#exclusivedisjunctiontoimplication)
- [Tests](#tests)
  * [atomic](#atomic)
  * [constant](#constant)
  * [negationOperator](#negationoperator)
  * [conjunctionOperator](#conjunctionoperator)
  * [disjunctionOperator](#disjunctionoperator)
  * [negativeConjunctionOperator](#negativeconjunctionoperator)
  * [negativeDisjunctionOperator](#negativedisjunctionoperator)
  * [junctionOperator](#junctionoperator)
  * [negativeJunctionOperator](#negativejunctionoperator)
  * [implicationOperator](#implicationoperator)
  * [negativeImplicationOperator](#negativeimplicationoperator)
  * [biimplicationOperator](#biimplicationoperator)
  * [exclusiveDisjunctionOperator](#exclusivedisjunctionoperator)
  * [binaryOperator](#binaryoperator)
  * [normalFormOperators](#normalformoperators)
  * [atomicNegation](#atomicnegation)
  * [atomicConjunction](#atomicconjunction)
  * [atomicDisjunction](#atomicdisjunction)
- [Functions](#functions)
  * [Basic Functions](#basic-functions)
    + [logicSetOptions](#logicsetoptions)
    + [logicParse](#logicparse)
    + [logicGetError](#logicgeterror)
    + [logicStringify](#logicstringify)
    + [logicEvaluate](#logicevaluate)
    + [logicSort](#logicsort)
  * [Expression Inspection](#expression-inspection)
    + [logicGetOperators](#logicgetoperators)
    + [logicGetVariables](#logicgetvariables)
    + [logicGetOperands](#logicgetoperands)
    + [logicGetExpression](#logicgetexpression)
  * [Expression Search](#expression-search)
    + [logicFindOperator](#logicfindoperator)
    + [logicFindExpression](#logicfindexpression)
    + [logicFindRuleApplications](#logicfindruleapplications)
  * [Expression Transformations](#expression-transformations)
    + [logicApplyRule](#logicapplyrule)
    + [logicApplyRules](#logicapplyrules)
    + [logicCreateExpression](#logiccreateexpression)
    + [logicReplaceExpression](#logicreplaceexpression)
    + [logicDeleteExpression](#logicdeleteexpression)
  * [Expression Simplifications](#expression-simplifications)
    + [logicSimplifyNNF](#logicsimplifynnf)
    + [logicSimplifyCNF](#logicsimplifycnf)
    + [logicSimplifyDNF](#logicsimplifydnf)
    + [logicSimplify](#logicsimplify)
  * [Basic Expression Tests](#basic-expression-tests)
    + [logicValid](#logicvalid)
    + [logicValued](#logicvalued)
    + [logicSorted](#logicsorted)
  * [Expression Normal Form Tests](#expression-normal-form-tests)
    + [logicCheckTests](#logicchecktests)
    + [logicCheckNNF](#logicchecknnf)
    + [logicCheckCNF](#logiccheckcnf)
    + [logicCheckDNF](#logiccheckdnf)
  * [Expression Simplification Tests](#expression-simplification-tests)
    + [logicSimplifiedNNF](#logicsimplifiednnf)
    + [logicSimplifiedCNF](#logicsimplifiedcnf)
    + [logicSimplifiedDNF](#logicsimplifieddnf)
    + [logicSimplified](#logicsimplified)
  * [Expression Comparison Tests](#expression-comparison-tests)
    + [logicIdentical](#logicidentical)
    + [logicEqual](#logicequal)
    + [logicEquivalent](#logicequivalent)
    + [logicAlwaysEqual](#logicalwaysequal)
    + [logicFindAlwaysEqualCounterexample](#logicfindalwaysequalcounterexample)


## Logic Language

The logic expressions accepted by the logic grammar consist of a set of operands connected with operators specific to propositional logic. Parentheses can also be used to group subexpressions inside larger expressions (or even around the whole expression, although it won't have any effect in this case).

- Operands can be either logic variables (representing propositions) or logic constants (_true_ and _false_).
  * Logic variables as single letters, either upper case or lower case, optionally followed by one or more digits.
  * Logic constants as the symbols `⊤`, `TRUE`, `true`, `T`, `1` for _true_, and `⊥`, `FALSE`, `false`, `F`, `0` for _false_.
- Operators are any of the following list, in precedence order (with the associated accepted representations):
  * _LPAREN_: left parenthesis, unary operator: `(`
  * _RPAREN_: right parenthesis, unary operator: `)`
  * _NOT_: negation, unary operator: `¬`, `~`, `!`, `-`
  * _NAND_: negated conjunction, binary operator: `⊼`, `↑`, `~/\`, `~&`, `~&&`, `!/\`, `!&`, `!&&`, `-/\`, `-&`, `-&&`
  * _AND_: conjunction, binary operator: `∧`, `/\`, `&`, `&&`, `*`, `.`
  * _NOR_: negated disjunction, binary operator: `⊽`, `↓`, `~\/`, `~|`, `~||`, `!\/`, `!|`, `!||`, `-\/`, `-|`, `-||`
  * _OR_: disjunction, binary operator: `∨`, `\/`, `|`, `||`, `+`
  * _NIF_: negated implication, binary operator: `↛`, `⇏`, `⊅`, `≠>`, `~>`
  * _IF_: implication, binary operator: `→`, `⇒`, `⊃`, `=>`, `->`
  * _XOR_: exclusive disjunction, binary operator: `⊕`, `≠`, `≢`, `⊻`, `^`, `<~>`
  * _IFF_: bi-implication, binary operator: `↔`, `⇔`, `≡`, `⊙`, `<=>`, `<->`, `=`

For generated expressions, the grammar will use the first symbol in each group by default. This can be changed through the use of language options, see below.

__Examples of propositional logic expressions__

```
¬(¬P ∨ ¬Q)
¬P ∨ ¬R ∧ Q
P → Q → R ↔ P ∧ Q → R
¬((P ∨ Q) ∧ ¬R)
```

### Operator precedence and associativity

The grammar applies the following precedence and associativity to the accepted operators, where lower numbers mean greater precedence.

| Operator | Precedence | Associativity |
| -------- | ---------- | ------------- |
| NOT      | 1          | right         |
| NAND     | 2          | none          |
| AND      | 3          | left          |
| NOR      | 4          | none          |
| OR       | 5          | left          |
| NIF      | 6          | none          |
| IF       | 7          | right         |
| XOR      | 8          | right         |
| IFF      | 9          | right         |

### Language/parser options

The accepted language can be customized through a number of options set with the help of the [logicSetOptions](#logicsetoptions) function. These options are:

- __strictParentheses__: In strict parentheses mode all binary operator subexpressions need to be enclosed in parentheses when used as operands in other expressions. In non-strict parentheses mode there's no such requirement, the parser using usual rules of precedence and associativity to interpret the expression. The default is `false`.

  __Examples of strict parentheses mode expressions__

  ```
  ¬P ∨ (¬R ∧ Q)
  (P ∨ R) ∨ Q
  ```

  __Examples of non-strict parentheses mode expressions__

  ```
  ¬P ∨ ¬R ∧ Q
  P ∨ R ∨ Q
  ```

- __operatorSymbols__: This option specifies the symbols the grammar will use for the given operators in generated expressions, and also the operator symbols it will accept when parsing expressions with _strictOperators_ mode enabled. The defaults are all symbols listed above for parsing, and the first symbols in each list for generation.

- __strictOperators__: In strict operators mode the grammar will only accept operators represented as one of the symbols in the list given as the _operatorSymbols_ option. In non-strict operators mode the grammar will accept all operator symbols listed above. The default is `false`.

- __constantSymbols__: This option specifies the symbols the grammar will use for constants (_true_, _false_) in generated expressions, and also the constant symbols it will accept when parsing expressions with _strictOperators_ mode enabled. The defaults are all symbols listed above for parsing, and the first symbols in each list for generation.

- __strictConstants__: In strict constants mode the grammar will only accept constants represented as one of the symbols in the list given as the _constantSymbols_ option. In non-strict constants mode the grammar will accept all constant symbols listed above. The default is `false`.

- __parseErrors__: When set to `true`, it lets functions raise an exception on errors like ungrammatical expressions. When `false`, in case of an error these functions return `null`.


## Transformation Rules

Some of the functions below take one or a list of transformation rules, and they apply those rules to expressions given as arguments. These rules correspond to propositional logic axioms or theorems. Most rules can be applied in two different directions, as indicated below. The forward direction is taken to be the direction that is useful in the process of reducing an expression to one of the normal forms, even if it results in a more complex expression. Here's a list of the rules that can be applied to expressions. The transformation formulas below are considered formula schemas, in that the variables can be consistently substituted with any other expressions.

### Transformation Rules Index

- [truthValues](#truthValues)
- [domination](#domination)
- [negation](#negation)
- [identity](#identity)
- [idempotence](#idempotence)
- [absorption](#absorption)
- [inverseAbsorption](#inverseabsorption)
- [commutativity](#commutativity)
- [associativity](#associativity)
- [distributivity](#distributivity)
- [deMorgan](#demorgan)
- [doubleNegation](#doublenegation)
- [negativeConjunction](#negativeconjunction)
- [negativeDisjunction](#negativedisjunction)
- [implication](#implication)
- [negativeImplication](#negativeimplication)
- [negativeImplicationToImplication](#negativeimplicationtoimplication)
- [biimplication](#biimplication)
- [biimplicationToImplication](#biimplicationtoimplication)
- [exclusiveDisjunction](#exclusivedisjunction)
- [exclusiveDisjunctionToImplication](#exclusivedisjunctiontoimplication)

### truthValues
- __Description:__ Transforms negated logic constants into the opposite values.
- __Formulas:__
  * _forward:_  
  `¬TRUE` => `FALSE`  
  `¬FALSE` => `TRUE`
  * _reverse:_  
  `TRUE` => `¬FALSE`  
  `FALSE` => `¬TRUE`

### domination
- __Description:__ Reduces conjunction/disjunction expressions to constants. Can only be applied in forward direction.
- __Formulas:__
  * _forward:_  
  `P ∧ FALSE` => `FALSE`  
  `P ∨ TRUE` => `TRUE`
  * _reverse:_ N/A

### complement
- __Description:__ Reduces conjunction/disjunction expressions with opposite terms to constants. Can only be applied in forward direction.
- __Formulas:__
  * _forward:_  
  `P ∧ ¬P` => `FALSE`  
  `P ∨ ¬P` => `TRUE`
  * _reverse:_ N/A

### identity
- __Description:__ Removes or adds redundant constants from conjunction/disjunction expressions.
- __Formulas:__
  * _forward:_  
  `P ∧ TRUE` => `P`  
  `P ∨ FALSE` => `P`
  * _reverse:_  
  `P` => `P ∧ TRUE`  
  `P` => `P ∨ FALSE`

### idempotence
- __Description:__ Removes redundant terms from conjunction/disjunction expressions.
- __Formulas:__
  * _forward:_  
  `P ∧ P` => `P`  
  `P ∨ P` => `P`
  * _reverse:_  
  `P` => `P ∧ P`  
  `P` => `P ∨ P`

### absorption
- __Description:__ Removes redundant terms from staggered conjunction/disjunction expressions. Can only be applied in forward direction.
- __Formulas:__
  * _forward:_  
  `P ∧ (P ∨ Q)` => `P`  
  `P ∨ (P ∧ Q)` => `P`
  * _reverse:_ N/A

### inverseAbsorption
- __Description:__ Removes redundant inverse terms from staggered conjunction/disjunction expressions. Can only be applied in forward direction.
- __Formulas:__
  * _forward:_  
  `P ∧ (¬P ∨ Q)` => `P ∧ Q`  
  `P ∨ (¬P ∧ Q)` => `P ∨ Q`
  * _reverse:_ N/A

### commutativity
- __Description:__ Reversed order of operands for conjunction/disjunction expressions. The two directions have identical effect.
- __Formulas:__
  * _forward:_
  * _reverse:_  
  `P ∧ Q` => `Q ∧ P`  
  `P ∨ Q` => `Q ∨ P`

### associativity
- __Description:__ Flattens staggered conjunction/disjunction expressions with the same operator. The two directions have identical effect.
- __Formulas:__
  * _forward:_
  * _reverse:_  
  `P ∧ (Q ∧ R)` => `P ∧ Q ∧ R`  
  `P ∨ (Q ∨ R)` => `P ∨ Q ∨ R`

### distributivity
- __Description:__ Spreads one operator over the other in staggered conjunction/disjunction expressions.
- __Formulas:__
  * _forward:_  
  `P ∧ (Q ∨ R)` => `(P ∧ Q) ∨ (P ∧ R)`  
  `P ∨ (Q ∧ R)` => `(P ∨ Q) ∧ (P ∨ R)`
  * _reverse:_  
  `(P ∧ Q) ∨ (P ∧ R)` => `P ∧ (Q ∨ R)`  
  `(P ∨ Q) ∧ (P ∨ R)` => `P ∨ (Q ∧ R)`

### deMorgan
- __Description:__ Spreads negation over terms of conjunction/disjunction expressions.
- __Formulas:__
  * _forward:_  
  `¬(P ∧ Q)` => `¬P ∨ ¬Q`  
  `¬(P ∨ Q)` => `¬P ∧ ¬Q`
  * _reverse:_  
  `¬P ∨ ¬Q` => `¬(P ∧ Q)`  
  `¬P ∧ ¬Q` => `¬(P ∨ Q)`

### doubleNegation
- __Description:__ Eliminates two successive negation operators.
- __Formulas:__
  * _forward:_  
  `¬¬P` => `P`
  * _reverse:_  
  `P` => `¬¬P`

### negativeConjunction
- __Description:__ Eliminates or introduces a negative conjunction operator based on its definition.
- __Formulas:__
  * _forward:_  
  `P ⊼ Q` => `¬(P ∧ Q)`
  * _reverse:_  
  `¬(P ∧ Q)` => `P ⊼ Q`

### negativeDisjunction
- __Description:__ Eliminates or introduces a negative disjunction operator based on its definition.
- __Formulas:__
  * _forward:_  
  `P ⊽ Q` => `¬(P ∨ Q)`
  * _reverse:_  
  `¬(P ∨ Q)` => `P ⊽ Q`

### implication
- __Description:__ Eliminates or introduces an implication operator based on its definition.
- __Formulas:__
  * _forward:_  
  `P → Q` => `¬P ∨ Q`
  * _reverse:_  
  `¬P ∨ Q` => `P → Q`

### negativeImplication
- __Description:__ Eliminates or introduces a negative implication operator based on its definition.
- __Formulas:__
  * _forward:_  
  `P ↛ Q` => `P ∧ ¬Q`
  * _reverse:_  
  `P ∧ ¬Q` => `P ↛ Q`

### negativeImplicationToImplication
- __Description:__ Eliminates or introduces a negative implication operator based on a definition involving implication operators.
- __Formulas:__
  * _forward:_  
  `P ↛ Q` => `¬(P → Q)`
  * _reverse:_  
  `¬(P → Q)` => `P ↛ Q`

### biimplication
- __Description:__ Eliminates or introduces an bi-implication operator based on its definition.
- __Formulas:__
  * _forward:_  
  `P ↔ Q` => `(P ∧ Q) ∨ (¬P ∧ ¬Q)`
  * _reverse:_  
  `(P ∧ Q) ∨ (¬P ∧ ¬Q)` => `P ↔ Q`

### biimplicationToImplication
- __Description:__ Eliminates or introduces an bi-implication operator based on a definition involving implication operators.
- __Formulas:__
  * _forward:_  
  `P ↔ Q` => `(P → Q) ∧ (Q → P)`
  * _reverse:_  
  `(P → Q) ∧ (Q → P)` => `P ↔ Q`

### exclusiveDisjunction
- __Description:__ Eliminates or introduces an exclusive disjunction operator based on its definition.
- __Formulas:__
  * _forward:_  
  `P ⊕ Q` => `(¬P ∧ Q) ∨ (P ∧ ¬Q)`
  * _reverse:_  
  `(¬P ∧ Q) ∨ (P ∧ ¬Q)` => `P ⊕ Q`

### exclusiveDisjunctionToImplication
- __Description:__ Eliminates or introduces an exclusive disjunction operator based on a definition involving implication operators.
- __Formulas:__
  * _forward:_  
  `P ⊕ Q` => `(P → ¬Q) ∧ (¬Q → P)`
  * _reverse:_  
  `(P → ¬Q) ∧ (¬Q → P)` => `P ⊕ Q`


## Tests

Function [logicCheckTests](#logicchecktests) below can take a list of tests to apply to a given expression. The section lists the tests currently implemented. The last four tests are used in specific normal form tests.

### Test Index

- [atomic](#atomic)
- [constant](#constant)
- [negationOperator](#negationoperator)
- [conjunctionOperator](#conjunctionoperator)
- [disjunctionOperator](#disjunctionoperator)
- [negativeConjunctionOperator](#negativeconjunctionoperator)
- [negativeDisjunctionOperator](#negativedisjunctionoperator)
- [junctionOperator](#junctionoperator)
- [negativeJunctionOperator](#negativejunctionoperator)
- [implicationOperator](#implicationoperator)
- [negativeImplicationOperator](#negativeimplicationoperator)
- [biimplicationOperator](#biimplicationoperator)
- [exclusiveDisjunctionOperator](#exclusivedisjunctionoperator)
- [binaryOperator](#binaryoperator)
- [normalFormOperators](#normalformoperators)
- [atomicNegation](#atomicnegation)
- [atomicConjunction](#atomicconjunction)
- [atomicDisjunction](#atomicdisjunction)

### atomic
- __Description:__ Checks whether the expression is atomic, that is a variable or constant, negated or not.

### constant
- __Description:__ Checks whether the expression is a constant.

### negationOperator
- __Description:__ Checks whether the expression's main operator is "NOT".

### conjunctionOperator
- __Description:__ Checks whether the expression's main operator is "AND".

### disjunctionOperator
- __Description:__ Checks whether the expression's main operator is "OR".

### negativeConjunctionOperator
- __Description:__ Checks whether the expression's main operator is "NAND".

### negativeDisjunctionOperator
- __Description:__ Checks whether the expression's main operator is "NOR".

### junctionOperator
- __Description:__ Checks whether the expression's main operator is "AND" or "OR".

### negativeJunctionOperator
- __Description:__ Checks whether the expression's main operator is "NAND" or "NOR".

### implicationOperator
- __Description:__ Checks whether the expression's main operator is "IF".

### negativeImplicationOperator
- __Description:__ Checks whether the expression's main operator is "NIF".

### biimplicationOperator
- __Description:__ Checks whether the expression's main operator is "IFF".

### exclusiveDisjunctionOperator
- __Description:__ Checks whether the expression's main operator is "XOR".

### binaryOperator
- __Description:__ Checks whether the expression's main operator is any except "NOT".

### normalFormOperators
- __Description:__ Checks whether all operators in the expression are "NOT", "AND", or "OR".

### atomicNegation
- __Description:__ Verifies whether all negations are at the atomic level, as it would result from repeated application of the [deMorgan](#demorgan) transformation rule.

### atomicConjunction
- __Description:__ Verifies whether all conjunctions are at the atomic level, as it would result from repeated application of the [distributivity](#distributivity) transformation rule of conjunction over disjunction.

### atomicDisjunction
- __Description:__ Verifies whether all disjunctions are at the atomic level, as it would result from repeated application of the [distributivity](#distributivity)  transformation rule of disjunction over conjunction.


## Functions

All functions that take expressions as arguments can work with either strings or parse trees generated in previous function calls. Authors should not rely on a particular structure of these parse trees, as that could change without notice in the future. All tree manipulation should be done through the functions below.

All functions that return expressions can generate them either as strings or parse trees. The result type is the same as the argument type, except for [logicParse](#logicparse) and [logicStringify](#logicstringify), which are meant to convert between the two types. When a function takes two or more expressions as arguments, the result type follows the type of the first expression.

Some functions can take a few option parameters that affect how the function is working or what kind of results it is returning. These options are specified as an optional javascript object where the keys are the parameter names and the values select the various options (most often `true` or `false`).

On demand through an option parameter, some functions can return extra information, like the number of steps applied in case of simplification functions. When such functions are used with parse trees, the extra information is attached as a property of the parse tree result. When the result is a string or boolean, it is boxed in a corresponding class (String or Boolean) object, so the property can be attached to it.

Search functions ([logicFindOperator](#logicfindoperator), [logicFindExpresion](#logicfindexpression), [logicFindRuleApplications](#logicfindruleapplications)) return results that might contain location information, depending on a `paths` option. This information is useful to guide or improve efficiency of later replacement operations. Authors should not rely on a particular structure of this location information, as it could change without notice.

Simplification functions might return the number of steps taken to do the simplification as additional information, depending on a `steps` option. This number of steps can be used to compare how close two expressions are to a given simplified form. Authors should not rely on particular values for the number of steps, as they could change without notice.

By default functions return `null` if they run into an error (like a parse error for instance). This behavior can be changed using the _parseErrors_ parser option below. Occasionally a function might return `undefined`, such cases are documented explicitly below.

### Function Index

- [Basic Functions](#basic-functions)
  * [logicSetOptions](#logicsetoptions)
  * [logicParse](#logicparse)
  * [logicGetError](#logicgeterror)
  * [logicStringify](#logicstringify)
  * [logicEvaluate](#logicevaluate)
  * [logicSort](#logicsort)
- [Expression Inspection](#expression-inspection)
  * [logicGetOperators](#logicgetoperators)
  * [logicGetVariables](#logicgetvariables)
  * [logicGetOperands](#logicgetoperands)
  * [logicGetExpression](#logicgetexpression)
- [Expression Search](#expression-search)
  * [logicFindOperator](#logicfindoperator)
  * [logicFindExpression](#logicfindexpression)
  * [logicFindRuleApplications](#logicfindruleapplications)
- [Expression Transformations](#expression-transformations)
  * [logicApplyRule](#logicapplyrule)
  * [logicApplyRules](#logicapplyrules)
  * [logicCreateExpression](#logiccreateexpression)
  * [logicReplaceExpression](#logicreplaceexpression)
  * [logicDeleteExpression](#logicdeleteexpression)
- [Expression Simplifications](#expression-simplifications)
  * [logicSimplifyNNF](#logicsimplifynnf)
  * [logicSimplifyCNF](#logicsimplifycnf)
  * [logicSimplifyDNF](#logicsimplifydnf)
  * [logicSimplify](#logicsimplify)
- [Basic Expression Tests](#basic-expression-tests)
  * [logicValid](#logicvalid)
  * [logicValued](#logicvalued)
  * [logicSorted](#logicsorted)
- [Expression Normal Form Tests](#expression-normal-form-tests)
  * [logicCheckTests](#logicchecktests)
  * [logicCheckNNF](#logicchecknnf)
  * [logicCheckCNF](#logiccheckcnf)
  * [logicCheckDNF](#logiccheckdnf)
- [Expression Simplification Tests](#expression-simplification-tests)
  * [logicSimplifiedNNF](#logicsimplifiednnf)
  * [logicSimplifiedCNF](#logicsimplifiedcnf)
  * [logicSimplifiedDNF](#logicsimplifieddnf)
  * [logicSimplified](#logicsimplified)
- [Expression Comparison Tests](#expression-comparison-tests)
  * [logicIdentical](#logicidentical)
  * [logicEqual](#logicequal)
  * [logicEquivalent](#logicequivalent)
  * [logicAlwaysEqual](#logicalwaysequal)
  * [logicFindAlwaysEqualCounterexample](#logicfindalwaysequalcounterexample)

## Basic Functions

These functions perform basic operations on expressions, like parsing, generating strings, sorting, evaluating, etc.

- [logicSetOptions](#logicsetoptions)
- [logicParse](#logicparse)
- [logicGetError](#logicgeterror)
- [logicStringify](#logicstringify)
- [logicEvaluate](#logicevaluate)
- [logicSort](#logicsort)

### logicSetOptions

__logicSetOptions__(_object = {}_)

- __Arguments:__
  * _object:_ `<Object>` - an option object containing settings as key-value pairs
- __Result:__ `<Object>` - an object containing the current set of options
- __Description:__ Sets the language/parser options to the settings given in the input object. These options are described in section [Language/parser options](#language/parser-options) above. Several options can be set in the same object. Returns the current set of options, including its original defaults.
- __Usage Examples:__

  ```js
  logicSetOptions({strictParentheses: true})
  ```
  sets the language to strict parentheses mode

  ```js
  logicSetOptions({operatorSymbols: {NOT: "~", AND: "&", OR: "|"}})
  ```
  sets the language operator symbols to the ones specified in the given object

  ```js
  logicSetOptions({strictOperators: true})
  ```
  sets the language to strict operators mode

  ```js
  logicSetOptions({constantSymbols: {true: "TRUE", false: "FALSE"}})
  ```
  sets the language constant symbols to the ones specified in the given object

  ```js
  logicSetOptions({strictConstants: true})
  ```
  sets the language to strict constant mode

  ```js
  logicSetOptions({parseErrors: true})
  ```
  sets the parser to the mode where it will raise exceptions in case of errors

### logicParse

__logicParse__(_expression_)

- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to parse, as a string or a tree
- __Result:__ `<Tree>` - a parse tree representing the given expression
- __Description:__ Parses the given expression and returns the parse tree. If the expression cannot be parsed, it returns `null` or raises a parse error, depending on the value of the _parseErrors_ option. If the expression is already a parse tree  a deep copy of it is returned.
- __Usage Examples:__

  ```js
  logicParse("¬P ∨ ¬R ∧ Q")
  ```
  => a parse tree representing the expression

### logicGetError

__logicGetError__(_expression_)

- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to parse, as a string or a tree
- __Result:__ `<Object>` - an error object describing a parse error generated while parsing the given expression
- __Description:__ Parses the given expression and returns `null` if successful. If the expression cannot be parsed, it returns the error object generated during the parse. The error object contains two properties: a `message` string and a `hash` of additional information. If the expression is already a parse tree it also returns `null`.
- __Usage Examples:__

  ```js
  logicGetError("¬P ∨ ¬R ∧ Q")
  ```
  => an error in _strictParentheses_ mode

### logicStringify

__logicStringify__(_expression_)

- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to stringify, as a string or a tree
- __Result:__ `<String>` - a logic expression string representing the given expression
- __Description:__ Generates a logic expression string representing the same expression as the input parse tree. When _strictParentheses_ language option is `false`, the generated expression will only have the minimum number of parentheses necessary to keep the original expression structure. If _strictParentheses_ is `true`, each binary operator will have its subexpression enclosed in parentheses. If the input expression is a string it is returned unchanged.
- __Usage Examples:__

  ```js
  logicStringify(tree)
  ```
  => `¬P ∨ ¬R ∧ Q` if `tree` is the tree generated from the same expression by `logicParse`

  ```js
  logicStringify(tree)
  ```
  => `"¬P ∨ (¬R ∧ Q)"` for the same tree with _strictParentheses_ set to `true`

### logicEvaluate

__logicEvaluate__(_expression_, _bindings = null_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to evaluate, as a string or a tree
  * _bindings:_ `<Object>` - an optional object representing an object of variable bindings
- __Result:__ `<Boolean|Undefined>` - a logic value (`true` or `false`) representing the expression value, or `undefined` if unknown
- __Description:__ Returns a logic value determined by evaluating the given logic expression according to the operators' truth tables. Variables in the expression are evaluated against their values in the _bindings_ object, if present, otherwise in the tutor's variable table. The _bindings_ object should be either a generic object whose properties are the variable names, or an object that implements a `get` method, taking a variable name as an argument. Missing variables are considered unknown, which might lead to the whole expression to evaluate to unknown. In this case the function returns `undefined`.
- __Usage Examples:__

  ```js
  logicEvaluate("P ∧ TRUE", {P: false})
  ```
  => `false`

  ```js
  logicEvaluate("P ∧ TRUE", {P: true})
  ```
  => `true`

  ```js
  logicEvaluate("P ∧ TRUE")
  ```
  => `undefined`

  ```js
  logicEvaluate("P ∨ TRUE")
  ```
  => `true` no matter what the value of variable `P` is

### logicSort

__logicSort__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to sort, as a string or a tree
- __Result:__ `<String|Tree>` - a logic expression as a string or a tree, representing the sorted expression
- __Description:__ Returns the expression sorted structurally. The sorting moves more complex subexpressions towards the end of the expression. The negation operator is not considered to contribute to expression complexity, although a negated expression is sorted after the same unnegated expression.
- __Usage Examples:__

  ```js
  logicSort("¬R ∧ Q ∨ ¬P")
  ```
  => `"¬P ∨ Q ∧ ¬R"`

  ```js
  logicSort("¬((P ∨ Q) ∧ ¬R) ∧ S")
  ```
  => `"S ∧ ¬(¬R ∧ (P ∨ Q))"`

## Expression Inspection

These functions search a given expression for generic types of elements and return the elements found.

- [logicGetOperators](#logicgetoperators)
- [logicGetVariables](#logicgetvariables)
- [logicGetOperands](#logicgetoperands)
- [logicGetExpression](#logicgetexpression)

### logicGetOperators

__logicGetOperators__(_expression_, _{symbols = false, local = false}_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to search, as a string or a tree
  * _symbols:_ `<Boolean>` - an option boolean indicating whether the results should be the actual symbols used, or rather operator names
  * _local:_ `<Boolean>` - an option boolean indicating search scope
- __Result:__ `<Array<String>>` - an array of operator strings representing all operators in the expression
- __Description:__ If _local_ is `false`, it returns the array of operators in the given expression. If _symbols_ is true, it will return the actual symbols used in the expression, otherwise it will return the operator names in the operator list above. The list is sorted by the order of the operators in the expression (inorder tree traversal) and can contain duplicates. If _local_ is `true`, it returns only the main operator of the given expression, again in a form according to the _symbols_ option.
- __Usage Examples:__

  ```js
  logicGetOperators("¬R ∧ Q ∨ ¬P")
  ```
  => `["NOT", "AND", "OR", "NOT"]`

  ```js
  logicGetOperators("¬(¬P ∨ ¬Q)", {symbols: true})
  ```
  => `["¬", "¬", "∨", "¬"]`

  ```js
  logicGetOperators("P → Q → R ↔ P ∧ Q → R")
  ```
  => `["IF", "IF", "IFF", "AND", "IF"]`

  ```js
  logicGetOperators("¬R ∧ Q ∨ ¬P", {local: true})
  ```
  => `"OR"`

  ```js
  logicGetOperators("¬(¬P ∨ ¬Q)", {symbol: true, local: true})
  ```
  => `"¬"`

  ```js
  logicGetOperators("P → Q → R ↔ P ∧ Q → R", {local: true})
  ```
  => `"IFF"`

### logicGetVariables

__logicGetVariables__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to search, as a string or a tree
- __Result:__ `<Array<String>>` - an array of strings representing all variables in the expression
- __Description:__ Returns the list (as a Javascript array) of variables names in the given expression. The list is sorted by the order of the variables in the expression (inorder tree traversal) and can contain duplicates.
- __Usage Examples:__

  ```js
  logicGetVariables("¬R ∧ Q ∨ ¬P")
  ```
  => `["R", "Q", "P"]`

  ```js
  logicGetVariables("¬(¬P ∨ ¬Q)")
  ```
  => `["P", "Q"]`

  ```js
  logicGetVariables("P → Q → R ↔ P ∧ Q → R")
  ```
  => `["P", "Q", "R", "P", "Q", "R"]`

### logicGetOperands

__logicGetOperands__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to search, as a string or a tree
- __Result:__ `<Array<String|Tree>>` - an array of subexpressions as strings or trees, representing the operands for the main expression operator
- __Description:__ Returns the list (as a Javascript array) of operands for the main operator in the given expression. The components of the list are either strings or parse trees, depending on the type of the given expression. The list is sorted in the order the operands occur in the expression.
- __Usage Examples:__

  ```js
  logicGetOperands("¬R ∧ Q ∨ ¬P")
  ```
  => `["¬R ∧ Q", "¬P"]`

  ```js
  logicGetOperands("¬(¬P ∨ ¬Q)")
  ```
  => `["¬P ∨ ¬Q"]`

  ```js
  logicGetOperands("P → Q → R ↔ P ∧ Q → R")
  ```
  => `["P → Q → R", "P ∧ Q → R"]`

### logicGetExpression

__logicGetExpression__(_expression_, {_start = 0_, _end = Infinity_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to search, as a string or a tree
  * _start:_ `<Integer>` - an option integer representing the start index in the expression string (defaulting to 0)
  * _end:_ `<Integer>` - an option integer representing the end index in the expression string (defaulting to the end of the expression)
- __Result:__ `<String|Tree>` - a subexpression as string or tree, representing the expression between the given indices
- __Description:__ Returns a subexpression that represents the expression between the given indices of the whole expression string. It only works on expressions that result from parsing a string, without any other manipulations. The indices need to spread a proper subexpression, otherwise the result is `null` (but extra spaces around the subexpression are acceptable).
- __Usage Examples:__

  ```js
  logicGetExpression("¬P ∧ Q ∨ ¬Q ∧ R")
  ```
  => `"¬P ∧ Q ∨ ¬Q ∧ R"`

  ```js
  logicGetExpression("¬P ∨ ¬Q ∨ (R ∧ S)", {start: 5})
  ```
  => `"¬Q ∨ (R ∧ S)"`

  ```js
  logicGetExpression("(¬P ∧ Q) ∨ (¬Q ∧ R)", {start: 10, end: 19})
  ```
  => `"¬Q ∧ R"`

  ```js
  logicGetExpression("¬R ∧ Q ∧ ¬P", {start: 0, end: 6})
  ```
  => `"¬R ∧ Q"`

  ```js
  logicGetExpression("¬R ∧ Q ∧ ¬P", {start: 5, end: 7})
  ```
  => `"Q"`

  ```js
  logicGetExpression("¬R ∧ Q ∧ ¬P", {start: 5, end: 9})
  ```
  => `null`

## Expression Search

These functions search a given expression for occurrences of specific elements and return a list of subexpressions that contains those elements. Depending on an option, the result might contain location information that can be used in subsequent transformation operations.

- [logicFindOperator](#logicfindoperator)
- [logicFindExpression](#logicfindexpression)
- [logicFindRuleApplications](#logicfindruleapplications)

### logicFindOperator

__logicFindOperator__(_expression_, _operator_, {_paths = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to search, as a string or a tree
  * _operator:_ `<String>` - an operator string representing the name of the operator to search for
  * _paths:_ `<Boolean>` - an option boolean indicating whether to return location information in the result
- __Result:__ `<Array<String|Tree>>` - an array of expressions as (possibly boxed) strings or trees, representing subexpressions with the given operator
- __Description:__ Returns a list of subexpressions of the given _expression_ (including possibly the whole expression) that have the given _operator_ as its main operator. The _operator_ is one of the string names in the list of operators listed in [Logic Language](#logic-language). The result list is sorted by the order of the subexpression operators in the _expression_ (inorder tree traversal).
If _paths_ is set to `true`, the result will include location information in the form of paths that can be used subsequently in transformation operations. If the results are strings, they will be boxed in objects of String type, so path information can be attached.
- __Usage Examples:__

  ```js
  logicFindOperator("¬(¬P ∨ ¬Q)", "NOT")
  ```
  => `["¬(¬P ∨ ¬Q)", "¬P", "¬Q"]`

  ```js
  logicFindOperator("P → Q → R ↔ P ∧ Q → R", "IF")
  ```
  => `["P → Q → R", "Q → R", "P ∧ Q → R"]`

  ```js
  logicFindOperator("P ∧ Q ∧ R", "AND")
  ```
  => `["P ∧ Q", "P ∧ Q ∧ R"]`

  ```js
  logicFindOperator("P ∧ Q ∧ R", "AND", {paths: true})
  ```
  => `[[String: "P ∧ Q"] {path: ...}, [String: "P ∧ Q ∧ R"] {path: ...}]`

### logicFindExpression

__logicFindExpression__(_expression_, _subexpression_, {_paths = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to search, as a string or a tree
  * _subexpression:_ `<String|Tree>` - a logic subexpression to search for, as a string or a tree
  * _paths:_ `<Boolean>` - an option boolean indicating whether to return location information in the result
- __Result:__ `<Array<String|Tree>>` - an array of expressions as strings or trees, representing subexpressions equal to the given subexpression
- __Description:__ Returns a list of subexpressions of the given expression (including possibly the whole expression) that are equal to the given subexpression. The test is done at the parse tree level, not at the string level. The list is sorted by the order of the subexpression operators in the expression (inorder tree traversal).
If _paths_ is set to `true`, the result will include location information in the form of paths that can be used subsequently in transformation operations. If the results are strings, they will be boxed in objects of String type, so path information can be attached.
- __Usage Examples:__

  ```js
  logicFindExpression("P → Q → R ↔ P ∧ Q → R", "Q → R")
  ```
  => `["Q → R"]`

  ```js
  logicFindExpression("P ∨ Q ∨ R ∨ S", "Q ∨ R", {paths: true})
  ```
  => `[String: "Q ∨ R"] {path: ...}`

### logicFindRuleApplications

__logicFindRuleApplications__(_expression_, _rule_, {_reverse = false_, _paths = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to search, as a string or a tree
  * _rule:_ `<String>` - a rule name string to search for
  * _reverse:_ `<Boolean>` - an option boolean indicating application direction
  * _paths:_ `<Boolean>` - an option boolean indicating whether to return location information in the result
- __Result:__ `<Array<String|Tree>>` - an array of expressions as strings or trees, representing subexpressions that the given rule can be applied to in the indicated direction
- __Description:__ Returns a list of subexpressions of the given expression, where each subexpression is a possible target for applying the rule specified in the second argument. The _rule_ name is one of the names in the list of rules in section [Transformation Rules](#transformation-rules). _reverse_ specifies whether the rule should be applied in 'reverse' direction, see the rule descriptions. The list is sorted in the order of the subexpression operators in the expression (inorder tree traversal).
If _paths_ is set to `true`, the result will include location information in the form of paths that can be used subsequently in transformation operations. If the results are strings, they will be boxed in objects of String type, so path information can be attached.
- __Usage Examples:__

  ```js
  logicFindRuleApplications("¬(¬P ∨ ¬Q)", "deMorgan")
  ```
  => `["¬(¬P ∨ ¬Q)"]`

  ```js
  logicFindRuleApplications("¬(¬P ∨ ¬Q)", "deMorgan", {reverse: true})
  ```
  => `["¬P ∨ ¬Q"]`

  ```js
  logicFindRuleApplications("¬(¬P ∨ ¬Q)", "deMorgan", {reverse: true, paths: true})
  ```
  => `[[String: "¬P ∨ ¬Q"] {path: ...}]`

  ```js
  logicFindRuleApplications("P → Q → R ↔ P ∧ Q → R", "implication")
  ```
  => `["P → Q → R", "Q → R", "P ∧ Q → R"]`

## Expression Transformations

These functions perform specific transformations on given expressions.

- [logicApplyRule](#logicapplyrule)
- [logicApplyRules](#logicapplyrules)
- [logicCreateExpression](#logiccreateexpression)
- [logicReplaceExpression](#logicreplaceexpression)
- [logicDeleteExpression](#logicdeleteexpression)

### logicApplyRule

__logicApplyRule__(_expression_, _rule_, _subexpression = null_, {_reverse = false_, _index = undefined_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to transform, as a string or a tree
  * _rule:_ `<String>` - a rule name string to apply
  * _subexpression:_ `<String|Tree>` - a subexpression occurrence as a string or tree
  * _reverse:_ `<Boolean>` - an option boolean indicating direction
  * _index:_ `<Integer>` - an option integer representing the rule occurrence or subexpression index
- __Result:__ `<String|Tree>` - an expression as a string or tree, representing the result of applying the given rule to one or more subexpressions in the given expression
- __Description:__ Returns an expression that is the result of applying the rule in the given second argument to the expression in the first argument. _reverse_ indicates whether the rule is applied in the 'reverse' direction. If _subexpression_ is present, the rule will be applied on occurrences of it as long as it is a proper subexpression of the given _expression_. If _index_ is also present, it selects the occurrence of _subexpression_ to apply the rule to. If _index_ is missing, the _subexpression_ can contain _path_ information to select which occurrence to target. If neither _index_ or a _path_ are present, all occurrences of the _subexpression_ in the given _expression_ will have the rule applied to them. If _subexpression_ is missing, _index_ indicates which occurrence of the rule in the given _expression_ should be replaced. If _index_ and _subexpression_ are both missing, all occurrences of the rule are replaced. If _rule_ is missing or the rule cannot be found, or the _subexpression_ cannot be found, it returns the given expression unchanged.
- __Usage Examples:__

  ```js
  logicApplyRule("P → Q → R ↔ P ∧ Q → R", "implication")
  ```
  => `"¬P ∨ (¬Q ∨ R) ↔ ¬(P ∧ Q) ∨ R"`

  ```js
  logicApplyRule("P → Q → R ↔ P ∧ Q → R", "implication", {index: 0})
  ```
  => `"¬P ∨ (Q → R) ↔ P ∧ Q → R"`

  ```js
  logicApplyRule("P → Q → R ↔ P ∧ Q → R", "implication", {index: 1})
  ```
  => `"P → ¬Q ∨ R ↔ P ∧ Q → R"`

  ```js
  logicApplyRule("P → Q → R ↔ P ∧ Q → R", "implication", {index: 2})
  ```
  => `"P → Q → R ↔ ¬(P ∧ Q) ∨ R"`

  ```js
  logicApplyRule("P → Q → R ↔ Q → R", "implication", "Q → R")
  ```
  => `"P → ¬Q ∨ R ↔ ¬Q ∨ R"`

  ```js
  logicApplyRule("P → Q → R ↔ Q → R", "implication", "Q → R", {index: 0})
  ```
  => `"P → ¬Q ∨ R ↔ Q → R"`

  ```js
  logicApplyRule("P → Q → R ↔ Q → R", "implication", "Q → R", {index: 1})
  ```
  => `"P → Q → R ↔ ¬Q ∨ R"`

  ```js
  logicApplyRule("P → Q → R ↔ Q → R", "implication", [String: "Q → R"] {path: ...})
  ```
  => `"P → ¬Q ∨ R ↔ Q → R"`

### logicApplyRules

__logicApplyRules__(_expression_, _rules = []_, {_reverse = false_, _local = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to transform, as a string or a tree
  * _rules:_ `<String|Array>` - a rule name string or an array of rule names to apply
  * _reverse:_ `<Boolean>` - an option boolean indicating direction
  * _local:_ `<Boolean>` - an option boolean indicating transformation scope
- __Result:__ `<String|Tree>` - an expression as a string or tree, representing the result of applying the given rules to the given expression
- __Description:__ Returns an expression that is the result of applying the rule or rules in the given second argument to the expression in the first argument. _reverse_ indicates whether the rules are applied in the 'reverse' direction. _local_ indicates whether the rules are applied only to the main operator in the expression rather than to the whole expression. So if it is missing, the rules are applied to the whole expression. If _rules_ is missing or empty, it returns the expression unchanged.
- __Usage Examples:__

  ```js
  logicApplyRules("¬(¬P ∨ ¬Q)", "deMorgan")
  ```
  => `"¬¬P ∧ ¬¬Q"`

  ```js
  logicApplyRules("¬(¬P ∨ ¬Q)", "deMorgan", {reverse: true, global: true})
  ```
  => `"¬¬(P ∧ Q)"`

  ```js
  logicApplyRules("¬(¬P ∨ ¬Q)", ["deMorgan", "doubleNegation"], {global: true})
  ```
  => `"P ∧ Q"`

  ```js
  logicApplyRules("P → Q → R ↔ P ∧ Q → R", "implication", {global: true})
  ```
  => `"¬P ∨ (¬Q ∨ R) ↔ ¬(P ∧ Q) ∨ R"`

### logicCreateExpression

__logicCreateExpression__(_operator_, _expression_, _expressions..._)
- __Arguments:__
  * _operator:_ `<String>` - an operator string to use in new expression
  * _expression_: `<String|Tree>` - a logic expression specified as a string or a tree
  * _expressions...:_ `<String|Tree>...` - a sequence of one or more logic expressions, each specified as a string or a tree
- __Result:__ `<String|Tree>` - a new logic expression as a string or tree, representing the result of creating a new expression with the given operator and operands
- __Description:__ Returns a new expression created by using the given _operator_ as the main operator, the given _expression_ as the first or only operand, and the other given _expressions..._ as the rest of the operands. Returns `null` if not enough operands are provided. Ignores any extra operands (but "AND" and "OR" operators can take any number of operands higher or equal than 2). The _operator_ is one of the string names in the list of operators listed in [Logic Language](#logic-language).
- __Usage Examples:__

  ```js
  logicCreateExpression("OR", "P", "Q ∨ P ∧ S")
  ```
  => `"P ∨ (Q ∨ P ∧ S)"`

  ```js
  logicCreateExpression("AND", "P ∨ Q ∨ P ∧ S", "Q")
  ```
  => `"(P ∨ Q ∨ P ∧ S) ∧ Q"`

### logicReplaceExpression

__logicReplaceExpression__(_expression_, _oldsubexpression_, _newsubexpression_, {_index = undefined_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to change, as a string or a tree
  * _oldsubexpression:_ `<String|Tree>` - a logic subexpression to replace, as a string or a tree
  * _newsubexpression:_ `<String|Tree>` - a logic subexpression to replace with, as a string or a tree
  * _index:_ `<Integer>` - an option integer representing the old subexpression index
- __Result:__ `<String|Tree>` - an expression as a string or tree, representing the result of the replacement
- __Description:__ Returns a new expression that is the result of replacing the _oldsubexpression_ with the _newsubexpression_ in the given _expression_. The _index_ parameter can be an index used to select among multiple occurrences of the given _oldsubexpression_. If the _index_ parameter is missing and _oldsubexpression_ is obtained through a previous _logicFind..._ call with a _paths_ option of `true`, it already contains location information allowing for its efficient retrieval within _expression_. If _subexpression_ does not include location information and _index_ is undefined, the function will replace all occurrences of the _oldsubexpression_ with _newsubexpression_.
- __Usage Examples:__

  ```js
  logicReplaceExpression("P ∨ Q ∨ P ∧ S", "P", "V ∧ W", {index: 0})
  ```
  => `"V ∧ W ∨ Q ∨ P ∧ S"`

  ```js
  logicReplaceExpression("P ∨ Q ∨ P ∧ S", "P", "V ∧ W", {index: 1})
  ```
  => `"P ∨ Q ∨ (V ∧ W) ∧ S"`

  ```js
  logicReplaceExpression("P ∨ Q ∨ P ∧ S", "P", "V ∧ W")
  ```
  => `"V ∧ W ∨ Q ∨ (V ∧ W) ∧ S"`

### logicDeleteExpression

__logicDeleteExpression__(_expression_, _subexpression_, {_index = undefined_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to change, as a string or a tree
  * _subexpression:_ `<String|Tree>` - a logic subexpression to delete, as a string or a tree
  * _index:_ `<Integer>` - an option integer representing the subexpression index
- __Result:__ `<String|Tree>` - an expression as a string or tree, representing the result of the deletion
- __Description:__ Returns a new expression that is the result of deleting the _subexpression_, together with its corresponding operators, from the given _expression_. The _index_ parameter can be a 0-based index used to select among multiple occurrences of the given _subexpression_. If the _index_ parameter is missing and _subexpression_ is obtained through a previous _logicFind..._ call with a _paths_ option of `true`, it already contains location information allowing for its efficient retrieval within _expression_.  If _subexpression_ does not include location information and _index_ is undefined, the function will delete all occurrences of the _subexpression_ in _expression_.
- __Usage Examples:__

  ```js
  logicDeleteExpression("P ∨ Q ∨ P ∧ S", "P", {index: 0})
  ```
  => `"Q ∨ P ∧ S"`

  ```js
  logicDeleteExpression("P ∨ Q ∨ P ∧ S", "P", {index: 1})
  ```
  => `"P ∨ Q ∨ S"`

  ```js
  logicDeleteExpression("P ∨ Q ∨ P ∧ S", "P")
  ```
  => `"Q ∨ S"`

## Expression Simplifications

These functions perform normalization of the given expressions to one of the three normal forms (negative, disjunctive, conjunctive) and also perform additional simplifications validated by propositional logic axioms with the aim of achieving the simplest normalized expressions. The resulting expressions are also ordered alphabetically.

- [logicSimplifyNNF](#logicsimplifynnf)
- [logicSimplifyCNF](#logicsimplifycnf)
- [logicSimplifyDNF](#logicsimplifydnf)
- [logicSimplify](#logicsimplify)

### logicSimplifyNNF

__logicSimplifyNNF__(_expression_, {_steps = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to simplify as a string or a tree
  * _steps:_ `<Boolean>` - an option boolean indicating whether the result should include the number of steps
- __Result:__ `<String|Tree>` - a negative normal form expression equivalent to the given expression, as a string or tree
- __Description:__ Returns an expression that represents the given expression reduced to negative normal form and simplified. If _steps_ is `true`, then the result will add a `steps` field that counts the number of steps in the simplification process.
- __Usage Examples:__

  ```js
  logicSimplifyNNF("¬(¬P ∨ ¬Q)")
  ```
  => `"P ∧ Q"`

  ```js
  logicSimplifyNNF("¬((P ∨ Q) ∧ ¬R)", {steps: true})
  ```
  => `[String: "R ∨ (¬P ∧ ¬Q)"] {steps: 5}`

### logicSimplifyCNF

__logicSimplifyCNF__(_expression_, {_steps = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to simplify as a string or a tree
  * _steps:_ `<Boolean>` - an option boolean indicating whether the result should include the number of steps
- __Result:__ `<String|Tree>` - a conjunctive normal form expression equivalent to the given expression, as a string or tree
- __Description:__ Returns an expression that represents the given expression reduced to conjunctive normal form and simplified. If _steps_ is `true`, then the result will add a `steps` field that counts the number of steps in the simplification process.
- __Usage Examples:__

  ```js
  logicSimplifyCNF("¬(¬P ∨ ¬Q)")
  ```
  => `"P ∧ Q"`

  ```js
  logicSimplifyCNF("¬((P ∨ Q) ∧ ¬R)", {steps: true})
  ```
  => `[String: "(¬P ∨ R) ∧ (¬Q ∨ R)"] {steps: 6}`

### logicSimplifyDNF

__logicSimplifyDNF__(_expression_, {_steps = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to simplify as a string or a tree
  * _steps:_ `<Boolean>` - an option boolean indicating whether the result should include the number of steps
- __Result:__ `<String|Tree>` - a disjunctive normal form expression equivalent to the given expression, as a string or tree
- __Description:__ Returns an expression that represents the given expression reduced to disjunctive normal form and simplified. If _steps_ is `true`, then the result will add a `steps` field that counts the number of steps in the simplification process.
- __Usage Examples:__

  ```js
  logicSimplifyDNF("¬(¬P ∨ ¬Q)")
  ```
  => `"P ∧ Q"`

  ```js
  logicSimplifyDNF("¬((P ∨ Q) ∧ ¬R)", {steps: true})
  ```
  => `[String: "R ∨ ¬P ∧ ¬Q"] {steps: 15}`

### logicSimplify

__logicSimplify__(_expression_, {_steps = false_, _flat = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to simplify as a string or a tree
  * _steps:_ `<Boolean>` - an option boolean indicating whether the result should include the number of steps
  * _flat:_ `<Boolean>` - an option boolean indicating whether flat expressions should be preferred over shorter ones
- __Result:__ `<String|Tree>` - a normal form expression equivalent to the given expression, as a string or tree
- __Description:__ Returns an expression that represents the given expression reduced to one of the normal forms and simplified. The chosen normal form is the 'simplest' one, where 'simplest' is defined as having the lowest number of binary operators. However if _flat_ is `true` a flatter DNF or CNF expression will be preferred over a deeper NNF expression. If _steps_ is `true`, then the result will add a `steps` field that counts the number of steps in the simplification process.
- __Usage Examples:__

  ```js
  logicSimplify("¬((P ∨ Q) ∧ ¬R) ∧ S")
  ```
  => `"S ∧ (R ∨ ¬P ∧ ¬Q)"`

  ```js
  logicSimplify("¬((P ∨ Q) ∧ ¬R) ∧ S", {flat: true})
  ```
  => `"R ∧ S ∨ ¬P ∧ ¬Q ∧ S"`

  ```js
  logicSimplify("¬((P ∨ Q) ∧ ¬R) ∧ S", {steps: true, flat: true})
  ```
  => `[String: "R ∧ S ∨ ¬P ∧ ¬Q ∧ S"] {steps: 16}`

## Basic Expression Tests

These functions perform basic tests corresponding to some of the functions in section [Basic Functions](#basic-functions), that is they test whether the given expression would return a valid result or the same result when one of the basic functions is called on it.

- [logicValid](#logicvalid)
- [logicValued](#logicvalued)
- [logicSorted](#logicsorted)

### logicValid

__logicValid__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
- __Result:__ `<Boolean>` - a boolean value indication whether the given expression is valid or not
- __Description:__ Returns a boolean value that indicates whether the given expression is valid or not. Expression validity is checked by attempting to parse it. It corresponds to function [logicParse](#logicparse).
- __Usage Examples:__

  ```js
  logicValid("¬(¬P ∨ ¬Q)")
  ```
  => `true`

  ```js
  logicValid("¬(¬P ∨ ¬Q")
  ```
  => `false`

### logicValued

__logicValued__(_expression_, _bindings = null_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
  * _bindings:_ `<Object|null>` - an optional object representing a list of variable bindings
- __Result:__ `<Boolean>` - a boolean value indicating whether the given expression has a value or is unknown
- __Description:__ Returns a boolean value that indicates whether the given expression can be evaluated to a logic value or not (because some variables might be unknown). The test is performed by attempting to evaluate the expression using function `logicEvaluate`. Variables in the expression are evaluated against their values in the _bindings_ object, if present, otherwise in the tutor's variable table. The _bindings_ object should be either a generic object whose properties are the variable names, or an object that implements a `get` method, taking a variable name as an argument. Missing variables are considered unknown, in which case the function returns `false`. It corresponds to function [logicEvaluate](#logicevaluate).
- __Usage Examples:__

  ```js
  logicValued("¬(¬P ∨ ¬Q)")
  ```
  => `false`

  ```js
  logicValued("¬(¬P ∨ ¬Q)", {P: true, Q: false})
  ```
  => `true`

### logicSorted

__logicSorted__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
- __Result:__ `<Boolean>` - a boolean value indicating whether the given expression is sorted
- __Description:__ Returns a boolean value that indicates whether the given expression is sorted. The testing is done by sorting the expression and comparing the result against the original parsed expression. It corresponds to function [logicSort](#logicsort).
- __Usage Examples:__

  ```js
  logicSorted("¬((P ∨ Q) ∧ ¬R)")
  ```
  => `false`

  ```js
  logicSorted("¬(¬R ∧ (P ∨ Q))")
  ```
  => `true`

## Expression Normal Form Tests

These functions test whether the given expression satisfies some given tests or the criteria for one of the three normal forms (negation, disjunction, conjunction). They don't correspond directly to the _logicSimplify..._ functions in section [Expression Simplifications](#expression-simplifications), as they don't check if the expressions are also further simplified and sorted.

- [logicCheckTests](#logicchecktests)
- [logicCheckNNF](#logicchecknnf)
- [logicCheckCNF](#logiccheckcnf)
- [logicCheckDNF](#logiccheckdnf)

### logicCheckTests

__logiCheckTests__(_expression_, _tests = []_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
  * _tests:_ `<Array<String>>` - an array of tests to apply on the expression
- __Result:__ `<Boolean>` - a boolean value indicating if the given expression has passed all the given tests.
- __Description:__ Returns a boolean value that indicates whether the given expression passes all the tests in the _tests_ parameter. The list of currently implemented tests is described in section [Tests](#tests).
- __Usage Examples:__

  ```js
  logicCheckTests("¬(¬P ∨ ¬Q)", ["disjunctionOperator", "atomicNegation"])
  ```
  => `false`

  ```js
  logicCheckTests("¬P ∨ ¬Q", ["disjunctionOperator", "atomicNegation"])
  ```
  => `true`

### logicCheckNNF

__logicCheckNNF__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
- __Result:__ `<Boolean>` - a boolean value indicating if the given expression is in NNF
- __Description:__ Returns a boolean value that indicates whether the given expression is in negative normal form. The test is done by checking the conditions for the negative normal form.
- __Usage Examples:__

  ```js
  logicCheckNNF("¬(¬P ∨ ¬Q)")
  ```
  => `false`

  ```js
  logicCheckNNF("¬P ∨ ¬Q")
  ```
  => `true`

### logicCheckCNF

__logicCheckCNF__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
- __Result:__ `<Boolean>` - a boolean value indicating if the given expression is in CNF
- __Description:__ Returns a boolean value that indicates whether the given expression is in conjunctive normal form. The test is done by checking the conditions for the conjunctive normal form.
- __Usage Examples:__

  ```js
  logicCheckCNF("¬((P ∨ Q) ∧ ¬R)")
  ```
  => `false`

  ```js
  logicCheckCNF("(P ∨ Q) ∧ ¬R")
  ```
  => `true`

### logicCheckDNF

__logicCheckDNF__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
- __Result:__ `<Boolean>` - a boolean value indicating if the given expression is in DNF
- __Description:__ Returns a boolean value that indicates whether the given expression is in disjunctive normal form. The test is done by checking the conditions for the disjunctive normal form.
- __Usage Examples:__

  ```js
  logicCheckDNF("(P ∨ Q) ∧ ¬R")
  ```
  => `false`

  ```js
  logicCheckDNF("P ∧ ¬R ∨ Q ∧ ¬R")
  ```
  => `true`

## Expression Simplification Tests

These functions test whether the given expression is simplified to one of the three normal forms (negation, disjunction, conjunction). They correspond to the _logicSimplify..._ functions in section [Expression Simplifications](#expression-simplifications), tests being done by simplifying the expression to the corresponding normal form, and comparing the result against the original expression.

- [logicSimplifiedNNF](#logicsimplifiednnf)
- [logicSimplifiedCNF](#logicsimplifiedcnf)
- [logicSimplifiedDNF](#logicsimplifieddnf)
- [logicSimplified](#logicsimplified)

### logicSimplifiedNNF

__logicSimplifiedNNF__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
- __Result:__ `<Boolean>` - a boolean value indicating if the given expression is simplified NNF
- __Description:__ Returns a boolean value that indicates whether the given expression is in simplified negative normal form. The test is done by reducing the expression to negative normal form, simplifying it, and comparing the result against the original parsed expression. It corresponds to function [logicSimplifyNNF](#logicsimplifynnf).
- __Usage Examples:__

  ```js
  logicSimplifiedNNF("¬(¬P ∨ ¬Q)")
  ```
  => `false`

  ```js
  logicSimplifiedNNF("¬P ∨ ¬Q")
  ```
  => `true`

### logicSimplifiedCNF

__logicSimplifiedCNF__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
- __Result:__ `<Boolean>` - a boolean value indicating if the given expression is simplified CNF
- __Description:__ Returns a boolean value that indicates whether the given expression is in simplified conjunctive normal form. The test is done by reducing the expression to conjunctive normal form, simplifying it, and comparing the result against the original parsed expression. It corresponds to function [logicSimplifyCNF](#logicsimplifycnf).
- __Usage Examples:__

  ```js
  logicSimplifiedCNF("¬((P ∨ Q) ∧ ¬R)")
  ```
  => `false`

  ```js
  logicSimplifiedCNF("(P ∨ Q) ∧ ¬R")
  ```
  => `true`

### logicSimplifiedDNF

__logicSimplifiedDNF__(_expression_)
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
- __Result:__ `<Boolean>` - a boolean value indicating if the given expression is simplified DNF
- __Description:__ Returns a boolean value that indicates whether the given expression is in simplified disjunctive normal form. The test is done by reducing the expression to disjunctive normal form, simplifying it, and comparing the result against the original parsed expression. It corresponds to function [logicSimplifyDNF](#logicsimplifydnf).
- __Usage Examples:__

  ```js
  logicSimplifiedDNF("(P ∨ Q) ∧ ¬R")
  ```
  => `false`

  ```js
  logicSimplifiedDNF("P ∧ ¬R ∨ Q ∧ ¬R")
  ```
  => `true`

### logicSimplified

__logicSimplified__(_expression_, {_flat = false_})
- __Arguments:__
  * _expression:_ `<String|Tree>` - a logic expression to test as a string or a tree
  * _flat:_ `<Boolean>` - an option boolean indicating whether flat expressions should be preferred over shorter ones
- __Result:__ `<Boolean>` - a boolean value indicating if the given expression is simplified
- __Description:__ Returns a boolean value that indicates whether the given expression is in one of the simplified normal forms. The test is done by reducing the expression to one of the normal forms, simplifying it, and comparing the result against the original parsed expression. It corresponds to function [logicSimplify](#logicsimplify).
- __Usage Examples:__

  ```js
  logicSimplified("S ∧ (R ∨ ¬P ∧ ¬Q)")
  ```
  => `true`

  ```js
  logicSimplified("S ∧ (R ∨ ¬P ∧ ¬Q)", {flat: true})
  ```
  => `false`

  ```js
  logicSimplified("R ∧ S ∨ ¬P ∧ ¬Q ∧ S", {flat: true})
  ```
  => `true`

## Expression Comparison Tests

These functions perform comparison tests on two given expressions to determine if they are 'equivalent' from a specific point of view. They mostly work by applying one of the previous functions on the two expressions and comparing the results.

- [logicIdentical](#logicidentical)
- [logicEqual](#logicequal)
- [logicEquivalent](#logicequivalent)
- [logicAlwaysEqual](#logicalwaysequal)
- [logicFindAlwaysEqualCounterexample](#logicfindalwaysequalcounterexample)

### logicIdentical

__logicIdentical__(_expression1_, _expression2_)
- __Arguments:__
  * _expression1:_ `<String|Tree>` - a logic expression to compare as a string or a tree
  * _expression2:_ `<String|Tree>` - a logic expression to compare as a string or a tree
- __Result:__ `<Boolean>` - a boolean value indicating whether the given expressions are identical
- __Description:__ Returns a boolean value that indicates whether the two given expressions are identical. Identity is tested by parsing and sorting the two expressions and comparing the results, so two expressions ordered differently are still considered identical. It uses the function [logicSort](#logicsort).
- __Usage Examples:__

  ```js
  logicIdentical("(P ∨ Q) ∧ ¬R", "¬R ∧ (P ∨ Q)")
  ```
  => `true`

  ```js
  logicIdentical("(P ∨ Q) ∧ ¬R", "P ∨ Q ∧ ¬R")
  ```
  => `false`

### logicEqual

__logicEqual__(_expression1_, _expression2_, _bindings = null_)
- __Arguments:__
  * _expression1:_ `<String|Tree>` - a logic expression to compare as a string or a tree
  * _expression2:_ `<String|Tree>` - a logic expression to compare as a string or a tree
  * _bindings:_ `<Object>` - an optional object representing a list of variable bindings
- __Result:__ `<Boolean>` - a boolean value indicating whether the given expressions have the same value
- __Description:__ Returns a boolean value that indicates whether the two given expressions evaluate to the same logic value. The test is performed by evaluating the two expressions using function `logicEvaluate`, and comparing the results. Variables in the expression are evaluated against their values in the _bindings_ object, if present, otherwise in the tutor's variable table. The _bindings_ object should be either a generic object whose properties are the variable names, or an object that implements a `get` method, taking a variable name as an argument. If one of the two expressions evaluates to `undefined`, the comparison result is also `undefined`.
- __Usage Examples:__

  ```js
  logicEqual("P", "Q", {P: true, Q: true})
  ```
  => `true`

  ```js
  logicEqual("P", "Q", {P: true, Q: false})
  ```
  => `false`

  ```js
  logicEqual("P", "Q")
  ```
  => `undefined`

### logicEquivalent

__logicEquivalent__(_expression1_, _expression2_)
- __Arguments:__
  * _expression1:_ `<String|Tree>` - a logic expression to compare as a string or a tree
  * _expression2:_ `<String|Tree>` - a logic expression to compare as a string or a tree
- __Result:__ `<Boolean>` - a boolean value indicating whether the given expressions are equivalent
- __Description:__ Returns a boolean value that indicates whether the two given expressions are equivalent. The test is performed by reducing the two expressions to one of the simplified normal forms and comparing the results. It uses functions [logicSimplifyCNF](#logicsimplifycnf) and [logicSimplifyDNF](#logicsimplifydnf).
- __Usage Examples:__

  ```js
  logicEquivalent("(P ∨ Q) ∧ ¬R", "P ∧ ¬R ∨ Q ∧ ¬R")
  ```
  => `true`

  ```js
  logicEquivalent("¬(¬P ∨ ¬Q)", "P ∨ Q")
  ```
  => `false`

### logicAlwaysEqual

__logicAlwaysEqual__(_expression1_, _expression2_, {_counterexample = false_})
- __Arguments:__
  * _expression1:_ `<String|Tree>` - a logic expression to compare as a string or a tree
  * _expression2:_ `<String|Tree>` - a logic expression to compare as a string or a tree
  * _counterexample:_ `<Boolean>` - an option boolean indicating whether the result should include a counterexample
- __Result:__ `<Boolean>` - a boolean value indicating whether the given expressions have always the same values (are semantically equivalent)
- __Description:__ Returns a boolean value that indicates whether the two given expressions are semantically equivalent. The test is performed by checking whether their values are the same for all combinations of truth values assigned to their variables.
If _counterexample_ is `true` and the expressions are not always equal, the result will be a boxed Boolean with an attached `counterexample` field that lists one set of variable bindings under which the expressions have different truth values. 
- __Usage Examples:__

  ```js
  logicAlwaysEqual("(P ∨ Q) ∧ ¬R", "P ∧ ¬R ∨ Q ∧ ¬R")
  ```
  => `true`

  ```js
  logicAlwaysEqual("¬(¬P ∨ ¬Q)", "P ∨ Q", {counterexample: true})
  ```
  => `[Boolean false] {counterexample: {P: true, Q: false}}`

### logicFindAlwaysEqualCounterexample

__logicFindAlwaysEqualCounterexample__(_expression1_, _expression2_)
- __Arguments:__
  * _expression1:_ `<String|Tree>` - a logic expression to compare as a string or a tree
  * _expression2:_ `<String|Tree>` - a logic expression to compare as a string or a tree
- __Result:__ `<Object>` - a variable truth value binding set showing a case where the values of the given expressions are different
- __Description:__ Returns an object containing a list of variable bindings for which the two expressions have different values. The test is performed by checking whether their values are the same for all combinations of truth values assigned to their variables, and stopping when one is found where the values are different. If no difference is found for any truth values set, it returns `undefined`.
- __Usage Examples:__

  ```js
  logicFindAlwaysEqualCounterexample("(P ∨ Q) ∧ ¬R", "P ∧ ¬R ∨ Q ∧ ¬R")
  ```
  => `undefined`

  ```js
  logicFindAlwaysEqualCounterexample("¬(¬P ∨ ¬Q)", "P ∨ Q")
  ```
  => `{P: true, Q: false}`

[[Back to top|Logic Expressions]]

__[[Next >> Glossary|Glossary]]__