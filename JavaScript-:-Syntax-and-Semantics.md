## Data Types 
Data types in JavaScript are dynamic, meaning each variable can hold different data types. 

### Primitive Type
* `Boolean` : Returns a true | false value
* `Null` : Only a null value
* `Undefined` : When a variable has not been assigned any value the type is `undefined`
* `Number` : Any numbers between [2^53^ - 1, 2^53^ - 1]
* `BigInt` : Is another type of number, but when the value exceeds `Number.MAX_INTEGER` 
* `String` : A sequence of characters and or integers
* `Symbol` : Returns a `symbol` data type value, often used to add unique property keys <sup>[1](#f1)</sup>

### Objects <sup>[#](#f#)</sup>
Objects in JavaScript can be seen as a collection of data properties. These property values can be of any data type, and can be added and removed. These properties are identified using key values, which can be either a `symbol` or a `String` data type. 

## Operators

### Arithmetic Operators
* `+` : to add or concatenate (Strings)
* `-` : to subtract
* `*` : to multiply
* `/` : to divide
* `%` : to get the remainder of a division (modulus)
* `**` : to make a exponent
* `++` : to increase value by 1
* `--` : to decrease value by 1

### Comparison Operators
*  `==` : equal to (ignores data type)
* `===` : equal value and data type
* `!=` : not equal to
* `!===` : not equal value or data type

### Ternary Operator
* `?` : used in conditional statements <sup>[#](#f#)</sup>

### Type Operators
* `typeof` : returns the type of the variable
* `instanceof` : returns a Boolean value depending on whether the object is an instance of an object type 

### Bitwise Operators
* `&` : and
* `|` : or
* `~` : not
* `^` : xor
* `<<` : zero fill left shift
* `>>` : signed right shift
* `<<<` : zero fill right shift

## Comments
To write a `in-line` comment use `//`. For a comment block use`/**/`.
FORMAT: `//comment here` or `/* comment here */`
```JavaScript
// This is a comment

/* This is also a comment */

/* But this comment can be
   typed in multiple lines
   or
   sections
   aka
   block comment
 */ 
```


## Variables <sup>[#](#f#)</sup>
### Declaring & Initializing a variable 
To declare a variable, use the keywords `let` or `var` or `const`. 

FORMAT: `let variableName;` or `var variableName` 

> :bulb: Hint: If a variable is not initialized the type by default is `undefined`

```JavaScript
/* Example of declaring a variable wth 'let' and 'var' */

let blank1;			//no initialization needed yet, but type is 'undefined'
var blank2;			//no initialization needed yet, but type is 'undefined'

let x = 1;			//x holds the integer 1
var y = 'd';		//y holds the character 'd'

/* variables decleared with 'var' can be re-deleared */ 
var y = 2;			//now y holds the integer 2

/* to change the values declared by using 'let' just do it the normal way */
x = 2;				//now x holds the integer 2

/* variables with 'const' cannot be re-decleared and is immutable */
const FIXED = 2;	//FIXED has a fixed value of 2
```
### Casting Types
To convert a data type, use the data type to be converted to and wrap it around the value to be converted with parenthesis
FORMAT: `dataTypeToConvertTo(valueToBeConverted)`
```JavaScript
/* Example of converting data type */
var num = 5;				//num is currently a Number
var str = String(num) 		//str is a string type holding the value 5

console.log(num.toString()) //this prints the num but as a String type

console.log(Number(""))		//this returns 0
console.log(Number("5")) 	//this returns 5

/* Automatic type conversion */
var num = 5 + null 			//num = 5, null becomes 0
var num = "5" + 102			//num = 5102
var num = 5 + "102"			//num = 97
var num = "5" * "2"			//num = 10
```

### Multiple Values
To assign multiple values to multiple variables
FORMAT : `var [list_of_variables] = [list_of_values]`
```JavaScript
/* Assigning multiple values to multiple variables */

var [var1, var2, var3] = [1,2,3]
/*
 var 1 = 1
 var 2 = 2
 var 3 = 3
*/
```

### Output
To print the output to the console you would use `console` and the `log` function.
FOMAT: `console.log( Content Here )`

```JavaScript
/* Example of printing a variable to the terminal */
var toPrint = 5;

console.log(toPrint); 	// This will print 5 in the terminal
```

## Function  <sup>[#](#f#)</sup>
### Defining a function
To define a function use the keyword `function` . 
FORMAT: `function functionName ( function_param ) { function_body } `
```JavaScript
/* Example of declaring a function */

function sqr(n) {
	return n ** 2; //returns the square of value
}
```

---
# References
<a name = "f#">#</a> : [More On JavaScript Data Types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
<br/>
<a name = "f#">#</a>: [More On Symbol Data Type](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol)
<br/>
<a name = "f#">#</a>: [More On Variables](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Variables)
<br/>
<a name = "f#">#</a>: [More on Ternary Operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator)
<br/>
<a name = "f#">#</a>: [More on Operators](https://www.w3schools.com/js/js_operators.asp)
<br/>
<a name = "f#">#</a>: [More on Functions](https://www.w3schools.com/js/js_function_definition.asp)


[err]: https://github.com/CS2613-FA2021/journal-entries-Elliot-Chin/wiki/Page-Not-Found