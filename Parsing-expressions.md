Red's _parse_ dialect is powerful. However, despite a lot of useful tutos and help docs around, it can also be awful to use and debug.
Here are some rules and tricks I learnt on my way:
# Parsing arithmetic expressions
## Parsing an expression with parentheses
This is the first step required to write a game like [[24game.red|https://github.com/Palaing/redlib/blob/master/games/24game.red]].
### Most basic idea: 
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
### Operators precedence
So we need to distinguish between additive and multiplicative operators. For this, we will split our "op" rule into two rules, one for each:
```
mu: charset "*/"					; product (or quotient)
ad: charset "+-"					; sum (or difference)
```
And now consider that an expression is a sum (or difference) of terms, a term being a product (or quotient) of factors:
```
fact: ["(" expr ")" | number]		; factor: parenthesised expression or number
term: [fact any [mu fact]]			; term: factor or product of factors
expr: [term any [ad term]]			; expression: term or sum of terms
```
And still, our expression can be validated with:
```
print parse "43*(30+2)+3" expr
```
So what's the difference between those two versions?
* first one identified 3 "terms" linked by operators * and +
* second one identified a sum of 2 "terms"