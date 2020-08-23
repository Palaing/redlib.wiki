Red's _parse_ dialect is powerful. However, despite a lot of useful tutos and help docs around, it can also be awful to use and debug.
Here are some rules and tricks I learnt on my way.
> Note: I've trimmed all spaces out of expressions to simplify parsing. Resulting expressions like "43*(30+2)+3" will need spaces to be reinserted before the math expression can be evaluated. In the _24 game_, as numbers are single digits, simply insert a space after every character.

# Parsing arithmetic expressions
Parsing arithmetic expressions is required, for instance, to write a [[24 game|http://rosettacode.org/wiki/24_game/]] as in [[24game.red|https://github.com/Palaing/redlib/blob/master/games/24game.red]].
## First step 
* an expression is made of one of more terms, linked by operators
* a term is either a number or an expression

So we can do:
```
digit: charset "0123456789"			; any character between 1 and 9
number: [some digit]				; we only consider integers here
op: charset "*/+-"				; operator
term: ["(" expr ")" | number]			; term: parenthesised expression, or number
expr: [term any [op term]]			; expression: term or terms combined with operator
```
This is enough to validate an expression like this:
```
print parse "43*(30+2)+3" expr
```
But not to ensure it will be evaluated as expected by a non-Red user, because Red evaluates from left to right without considering operators precedence.

## Operators precedence
So we need to distinguish between additive and multiplicative operators. For this, we will split our "op" rule into two rules, one for each:
```
mu: charset "*/"					; product (or quotient)
ad: charset "+-"					; sum (or difference)
```
And now consider that an expression is a sum (or difference) of terms, a term being a product (or quotient) of factors:
```
fact: ["(" expr ")" | number]			; factor: parenthesised expression or number
term: [fact any [mu fact]]			; term: factor or product of factors
expr: [term any [ad term]]			; expression: term or sum of terms
```
And still, our expression can be validated with:
```
print parse "43*(30+2)+3" expr
```
Actually, we've almost rediscovered the math expression validator described in [[Introducing Parse|https://www.red-lang.org/2013/11/041-introducing-parse.html]]. We should have read the docs, that always helps. 👍 

So what's the difference between our two versions?
* first one identified 3 "terms" linked by operators * and +
* second one identified a sum of 2 "term"s, the first one ``43*(30+2)` being a product of 2 "fact"ors

That will become useful when we want to monitor operations evaluation order.
## Adding parentheses
Here comes the tricky part: we want to modify our expression, so that the Red interpreter can evaluate it and find what most non-Red people would expect.

Among the different ways to modify an expression (using collect and keep, or insert and remove...) we will use "change", which changes the input expression on the run.
So that "1+2\*3" does not evaluate (like Red would do) to (1+2)\*3 = 9 but (like Mr. Spock would) to 1+(2\*3) = 7, we need to add parentheses around multiplication operators \* and /.
### first version
The idea is, we need to identify any product/quotient, copy it to a variable, and replace it with that same variable wrapped between parentheses. So we change the "term" rule definition into:
```
term: [change copy t [fact any [mu fact]] (rejoin ["(" t ")"])]
```
and we get:
```
>> parse test: "1+2*3" expr
== true
>> print test
(1)+(2*3)
```
That's nice, despite an pair of useless parentheses around 1. It gets worse if there already were some parentheses in initial expression:
```
>> parse test: "1+(2*3)" expr
== true
>> print test
(1)+(((2*3)))
```
What happened? Term "(2*3)" was parsed several times (parse-trace is useful here to understand why and where), and each time a pair of parentheses was added...
### improved version
To avoid those redundant parentheses we must manage so that the code adding the parentheses is NOT evaluated 1/ if parentheses are already here, and 2/ if the term is a single number. Hence we change the "term" rule again, into:
```
term: [								; term: product of factors or unique factor
	"(" fact some [mu fact] ")"	|			; either product is enclosed in parentheses
	change copy e [fact some [mu fact]] (rejoin ["(" e ")"]) |	; or we add them
	fact							; for correct evaluation by Red interpreter
]
```
> Note: the order of alternatives is important! For instance if the last, single "fact" would come earlier, the parsing would catch a single "2" and fail to catch the whole "2*3" as a term.

As a result we get:
```
>> parse test: "1+2*3" expr
== true
>> print test
1+(2*3)
>> parse test: "1+(2*3)" expr
== true
>> print test
1+(2*3)
```
Quite nice.

# Parsing infix operators
Before finding in https://github.com/red/red/wiki/[DOC]-Guru-Meditations#define-infix-operators how to define infix operators in Red, I thought they could only be defined in Red/System, requiring compilation.

To emulate them and complete the [[Ternary logic|http://rosettacode.org/wiki/Ternary_logic]] task as in [[bof_noinfix.red|https://github.com/Palaing/redlib/blob/master/games/bof_noinfix.red]], I developed a parsing function rewriting infix expressions to their prefix form.

## Background
In ternary logic there are 3 possible values: "True", "False" and "Maybe", that we have named "oui", "non" and "bof" to avoid confusion with Red's True and False native values.

One unary (tnot) and several binary operators (tand, tor, timp, teq) are defined that combine these values. They are defined as Red functions. We would like to have them in infix format like op! values, using symbols "-", "&", "|"... and be able then to transform some expression using infix notation (like "a & b", "a | b") into an expression with prefix notation (like "tand a b", "tor a b").

## Basic building blocks
Having chosen to use symbols "-", "&", "|", "=>" and "<=>" for infix operators, we define a block that will enable us to *'select* the corresponding function for each of them:
```
ops: ["&" "tand" "|" "tor" "=>" "timp" "<=>" "teq"]
```
Then we define a rule *binop* to identify operators, and another rule *name* for variable names - considering that characters that are not part of our operators, or parentheses, will be part of variable names:
```
binop: ["&" | "|" | "=>" | "<=>"]
letter: complement charset "-&|<=>()"
name: [some letter]
```
## Terms and expressions validation
If only validation is considered, parsing ternary (or binary) logic expressions is very similar to parsing arithmetic expressions: there are expressions made of terms combined by operators, terms being either (variable or value) names or other expressions wrapped in parentheses.

So we could just do:
```
term: [opt #"-" ["(" expr ")" | name]]
expr: [term any [binop term]]
```
and validate some expressions:
```
foreach s ["-a" "a&b" "-a|(b&c)" "(-a)|b&c" "-(a)|b&c" "-(a|b)&c"] [
	print parse s expr ]
```
## Replacing infix with prefix operations
Now we need to change expressions. Unlike for arithmetic expressions above, we do not need to add parentheses. But we still need to keep existing ones and to make sure each operator-changing rule is evaluated once and only once, at the right place, not to spoil the global expression.

This can be achieved again with two sets of rules, one (`term1`, `expr1` below) that only checks the expression construct, and one (`term`, `expr`) that evaluates and changes it *only* once at the lowest level of this construct.

```
				; parsing rules that do not change input
	term1: [opt #"-" ["(" expr1 ")" | name]]
	expr1: [any [term1 binop] term1]
				; parsing rules that do change input
	term: [opt [#"-" keep ("tnot")] [keep "(" expr keep ")" | keep name]]
	expr: [any [copy t term1 copy o binop keep (rejoin[
		select ops o " " parse t [collect [term]]])] term]
```
