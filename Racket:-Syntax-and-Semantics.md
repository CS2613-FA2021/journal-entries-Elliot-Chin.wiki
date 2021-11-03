
## Data Types 

### Built In DataTypes <sup>[#](#f#)</sup> 

* `Booleans` : `#t`(true) or `#f` (false) values
* `numbers` : Integers / Doubles
	*  `Exact Numbers` : 
		* an arbitrarily large / small integer |
		* a rational that is exactly two arbitrarily large / small integers (fractional numbers) 
		*  a complex number with exact real and imaginary parts <sup>[#](#f#)</sup> 

	* `Inexact Numbers` :
		*  a IEEE floating point representation of a number 
		*  a complex number with real and imaginary parts that are in IEEE floating point format
		* a complex number with exact 0 real part with an inexact imaginary part	
			
* `Characters` : each character corresponds to a Unicode scalar value
* `String` : a fixed length array of characters
* `Byte` : an exact integer between the range of [0,255]
* `Symbol` : an atomic value that prints like an identifier preceded with " ' " 
* `Keyword` : similar to Symbol datatype, but is printed with the prefix " # "
* `Pairs` : a combination of 2 arbitrary values 
* `Vectors` : a fixed-length array of arbitrary values. 
* `Hash Tables` : implements a mapping from key to values
* `Boxes` : similar to a single-element vector
* `void` : takes any argument and returns `#<void>`
* `undefined` : sometimes used as the result of a reference whose value is not available yet

## Operators
###  Primitive Operators <sup>[#](#f#)</sup> 
* `+` : to compute the sum of all given numbers. 
* `-` : to subtract the second and following numbers from the first; negates the number if it is a single argument.
* `/` : to divide the first number by the second, and following numbers. 
* `*` : to compute the product of all given numbers.
* `abs` : to compute the absolute value of a real number
* `acos` : to compute the inverse of cos of a number *(arccosine)*
* `add1` : returns a number + 1 of the given number
* `angle` : to extract the angle given a complex number
* `asin` : to computer the inverse sin of a number *(arcsine)*
* `atan` : to computer the inverse tan of a number *(arctan)*

> :bulb: Hint : In Racket, the operators must be in front of the variables that would be using this operator.<br/>
> :bulb: Hint : All code that would be "instructions" to do something must be within `( statement(s) )`

```Racket
;Example of using operators in racket

(+ 1 1) 		; This means 1 + 1, result : 2
(- 2 3)			; This means 2 - 3, result : -1
(remainder 4 3)  	; This means 4 % 3, result : 1
```

## Comments
> :bulb: Hint : All comments do not need to be surrounded by `( )`.
### In-Line comment
Use the keyword `;` to specify that it is a comment. <br>
FORMAT : `; comment after this syntax`

```Racket
;Example of an in-line comment

;this is an inline comment
```

### Block comment
Use the symbols `#` followed by `|` to indicate the start of the block comment, and `|` followed by `#` to end the block comment.
```Racket
;Example of a block comment

#|
  This is a block of comment
  that can be written in multiple lines
  as long as its ended with this
|#
```
## Variables
To define a variable, use the keyword `define` along with the variable name and the value to assign to it.

FORMAT : `(define variableName <value>)`
```Racket
;Example of defining a variable

(define n 5)
```

## Functions <sup>[#](#f#)</sup> 
To define a function, use the keyword `define` along with the function name and any parameters that would be passed to this function.
> :bulb: Hint : Parameters in Racket do not require " , " to split each parameter

FORMAT : `(define (functionName param1 param2) (functionBody))`
```Racket
;Example of defining a function

#|
  An example of adding two numbers together
|#
(define (addition n1 n2)
  (+ n1 n2))		

(addition 1 2)	;this will print 3 
```

## Conditional Statements <sup>[#](#f#)</sup> 
To make conditional statements, use keywords `cond` or `if`.
<br>
FORMAT : `(cond [first condition] [second condition] [More conditions...])`
<br>
FORMAT : `(if (condition) <condition = #t> <condition = #f>`
```Racket
;Example of using conditional statements
(define (greater n1 n2)
  (cond
    [(> n1 n2) "Yes"]		; if n1 > n2, print yes
    [(< n1 n2) "No"]		; if n1 < n2, print no
    ))

(define (ifgreater n1 n2)
  (if (> n1 n2) "Yes" "No")); if n1 > n2, print yes, else print no


(greater 1 2)		; will print "No"
(ifgreater 1 2)		; will print "No"
```
## Loops
To use loops, use the keywords `for`<sup>[#](#f#)</sup>  or `while`<sup>[#](#f#)</sup> .
> :bulb: Hint : looping in Racket is usually done in recursion.

FORMAT : `(for ([variable list]) (do_something_with_each_variable))`
<br>
FORMAT : `(while (condition) (do something))`
<br>
```Racket
;Examples of loops in Racket

;For loop
(define lst '(2 3 4))

(for ([i lst])
  (display (+ i 1)))	; this will print 345

(while #t
  (display (1))			; this will keep printing 1
```
## List <sup>[#](#f#)</sup> 
To create a list, use the keyword `list` or `'` followed by `( list_contents)`.
<br>
FORMAT : `'(1 2 3)`
```Racket
;Example of creating a list 

(define lst '(2 3 4))	; This creates a list with the values 2,3,4
(list 2 3 4)			: This creates a list with the values 2,3,4
```

---
# References
<a name = "f#">#</a> : [More On Built In Data Types](https://docs.racket-lang.org/guide/datatypes.html "Racket Built In Data Types")
<br/>
<a name = "f#">#</a> : [Primitive Operators](https://download.racket-lang.org/docs/5.0/html/htdp-langs/beginner-abbr-prim-ops.html "More on Primitive Operators")
<br>
<a name = "f#">#</a> : [Functions](https://docs.racket-lang.org/algebraic/prelude.html#%28part._prelude~3afunctions%29 "More on Functions")
<br>
<a name = "f#">#</a> : [Conditional Statements](https://docs.racket-lang.org/reference/if.html "More on conditional statements")
<br>
<a name = "f#">#</a> : [For Loops](https://docs.racket-lang.org/guide/for.html "More on For loops")
<br>
<a name = "f#">#</a> : [While Loops](https://docs.racket-lang.org/dyoo-while-loop/index.html "More on While loops")
<br>
<a name = "f#">#</a> : [List](https://docs.racket-lang.org/reference/pairs.html "More on List")
