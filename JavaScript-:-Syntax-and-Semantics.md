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

### Logical Operators
* `&&` : and
* `||` : or
* `!` : not

### Bitwise Operators
* `&` : and
* `|` : or
* `~` : not
* `^` : xor
* `<<` : zero fill left shift
* `>>` : signed right shift
* `<<<` : zero fill right shift

## Comments
### Writing Comments
To write a `in-line` comment use `//`. For a comment block use`/**/`. <br/><br/>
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
To declare a variable, use the keywords `let` or `var` or `const`. <br/><br/>

FORMAT: `let variableName;` or `var variableName` 

> :bulb: Hint: If a variable is not initialized the type by default is `undefined`.  <br/>
> :bulb: Hint: `;` is optional in Javascript. It will automatically add it at the end when compiling.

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
To convert a data type, use the data type to be converted to and wrap it around the value to be converted with parenthesis. <br/><br/>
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
To assign multiple values to multiple variables. <br/><br/>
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
To print the output to the console you would use `console` and the `log` function. <br/><br/>
FOMAT: `console.log( Content Here )`

```JavaScript
/* Example of printing a variable to the terminal */
var toPrint = 5;

console.log(toPrint); 	// This will print 5 in the terminal
```

## Function <sup>[#](#f#)</sup>
### Defining a function
To define a function use the keyword `function` . <br/><br/>
FORMAT: `function functionName ( function_param ) { function_body } `
```JavaScript
/* Example of declaring a function */

function sqr(n) {
	return n ** 2; //returns the square of value
}
```

### Anonymous Functions <sup>[#](#f#)</sup>
Anonymous functions in JavaScript basically means functions without a name. Its often not accessible after its initial creation. 
> :bulb: HINT: You can assign a function to a variable and call the variable as the function name
```JavaScript
/* An example of an anonymous function */

let variableName = function() {
	console.log("This is an anon function");
}

variableName(); 	// This will perform the body of the function above

/* ---------------------------------------------------------------------- */
/* Using anonymous functions as an argument */

/**
* setTimeout: is a built in function that runs the code after a delay 
* @param {function} [args1] a function to be executed after delay 
* @param {Number}   [args2] the delay in ms 
*/
/* This will run the body of the anon function after 1 second delay */
setTimeout (function () {
	console.log("This is executed after 1 second delay")
}, 1000);

/* ---------------------------------------------------------------------- */
/* To immediately execute the function body */

(function() {
	console.log("Run this function immediately");
})();		// This will execute the function right away
```

### Arrow Functions <sup>[#](#f#)</sup>
Also known as lambda functions in other languages; use the keyword `=>`. <br/><br/>
FORMAT : `let variableName = (arguments) => function_body_here`
```JavaScript
/* Example of using Arrow Functions */

let variableName = () => console.log("Print this");
variableName();		//this will perform the command above

/* ---------------------------------------------------------------------- */
/*Example of arrow functions with arguments */

 let sum = (a,b,c) => a+b+c;
console.log(sum(1,2,3));		 //this will print the sum of 1+2+3 = (6)
```

### Function Closures <sup>[#](#f#)</sup>
Encapsulation works differently in JavaScript. To make a variable local (private) it needs to be declared with the keywords `let` | `var` | `const`. If a variable declared within a function does not start with any of those keywords it is considered to be a global variable (public) and can be accessed by other functions. 
```JavaScript
/* Example of local variables within functions and outside functions */
let globalVariable = 1;			//this creates a global variable with value 1

/**
* This function increases the value of globalVariable
*/
function increaseGlobal() {			
	globalVariable ++;		
}

/**
* This creates a local variable with the same name as the global variable
*/
function increaseLocal() {
	let globalVariable = 1;
	globalVariable ++; //this only increases the count locally
	console.log("This is the local variable within the function : " + globalVariable);
}

function globalVariableFunction() {
	anotherGlobalVariable = 1;	//this creates a global variable
}
	
anotherGlobalVariable++;		//this increases the count of the global variable

/**
* This prints the values within the 2 global variables
*/
function getCount() {
	console.log(globalVariable);
	console.log(anotherGlobalVariable);
}
```

## Conditional Statements 
Depending on the conditions given, it will make a decision on which body of code to perform
### If...Else Statements
If the condition is met it will execute the code within the `if` body else it will execute the body of the `else` statement.
<br/><br/>
FORMAT: `if (condition_is_true)  { perform_body} else {perform_this_instead}` <br/><br/>
FORMAT: `condition_true_or_false ? do_this_if_true : do_this_if_false`
```JavaScript
/* Example of conditional statements */
if (1 > 2) {			// if 1 > 2, it will print yes, else it will print no
	console.log("Yes");
} else {
	console.log("No");
}

/* ---------------------------------------------------------------------- */
/* Example of multiple if and else statements */

if (1 > 2) {			//if this statement is true, it prints "yes" and stop
	console.log("Yes");
} else if (2 > 3) {		//else if this statement is true, it prints "Also yes" and stops
	console.log("Also yes");
} else {				//else it will just print "No"
	console.log("No");
}
```
Conditional statements with more than 1 condition using the `logical operators`.  <br/><br/>
FORMAT: `if (condition1 && condition2) {execute body } else {execute body}`
```JavaScript
/* Example of conditional statement with more than 1 condition */

if (1 > 2 && 2 > 3) { //both conditions need to be true to print "Yes"
	console.log("Yes");
} else {
	console.log("No");
} 
```

### Switch Statements
Similar to if...else statements, but only compares if the given expression`==` the value to check. <br/><br/>
FORMAT: `switch (expression) : case [toCheck] : body_to_execute] break;`
```JavaScript
/* Example of switch statements in JavaScript */
switch (expression) {
	case 'To_Check1' : 
		// do something if expression == 'To_Check1'
		break;
	case 'To_Check2' :
		//do something if expression == 'To_Check2'
		break;
	default :
		//do this if none of the cases are met
}

/* ---------------------------------------------------------------------- */
/* Example of switch statement with more than 1 case to match */

switch (expression) {
	case 'to_check1':
	case 'to_check2':
		//do something if expression == 'to_check1' or 'to_check2'
		break;
	default:
		//do this if none of the cases are met
}
```

## Loops
### For Loops
To execute a statement multiple times.
<br/><br/>
FORMAT : `for (initial_expression; conditional_expression; incremental_expression) {loop body}`
<br/><br/>
For...In Loops : to print all the properties within an object 
<br/><br/>
FORMAT : `for (variable in object) {loop body}`
<br/><br/>
For...Of Loops : to print all the items within a iterable object
<br/><br/>
FORMAT : `for (variable of object) {loop body}`
```JavaScript
/* Example of using a for loop */

for (let i = 0; i < 10; i++) {
	console.log(i);		// This loop will print 0-9
}

/* ---------------------------------------------------------------------- */
/* Example of for (variable) in object */

let result = '';		// An empty variable

for (let i in object) {
	result += obj[i] + '<br>';	// Adds each property of object to result and adds a new line `<br>` after it 
}

/* ---------------------------------------------------------------------- */
/* Example of for (variable) of object */

const array = [2,3,4];		// An array with the values of 2,3,4
array.Property = 'additional Property' // Adding a property to the array

for (let i of array) {		// This will print the property value of the array
	console.log (i);		// This will print each number in array
}

for (let i in array) {		// This will print each property name of the array
	console.log (i);		// This will print the index, then the property name
}
```

### While Loops
To execute a statement multiple times.
<br/><br/>
FORMAT : `while (condition_is_true) {loop body}`
```JavaScript
/* Example of while loops */
while (true) {
	console.log ("This will keep running");	// This will keep looping
}
```

### Do...While Loops
To execute a statement once, then keep doing it while the condition is true.
<br/><br/>
FORMAT : `do {loop body} while (condition);`
```JavaScript
/* Example of Do...While loops */
do {
	console.log ("Keep Looping");	// This loop will keep looping
} while (true);
```

### Labeled Statements <sup>[#](#f#)</sup>
An identifier that lets you refer to it elsewhere in the program (usually used with loops). 
<br/><br/>
FORMAT: `labelName : statement`
```JavaScript
/* Example of using a label */
loop1:	// This is the label with the name 'loop1'
	while (true) {
		console.log ("Keep Printing");	//this will keep printing when called 
	}
/* ---------------------------------------------------------------------- */
/* Example of using labels with loops */

let i = 0;

breakLoop: 
	while (true) {						// outer loop will keep running
		console.log ("Print this");
		while (true) {					// inner loop keeps running until i == 5
			i++;
			if (i == 5) {				// if i == 5, break the outer loop
				break breakLoop;		//breaking the outer loop = breaking both loops
			}
		}
	}
```


## Arrays <sup>[#](#f#)</sup>
### Arrays
A list or sequence of data.
<br/><br/>
FORMAT: `const arrayName = [data];`
```JavaScript
/* Example of declaring an array and looping through it */
const array = [1,2,3,4,5]	// Declaration of an array

for (let a of array) {
	console.log (a);		// Prints each element in the array
}
```

### Looping Through Arrays
Another way to loop through an array would be to use `arrayName.forEach()` and can apply a function to them.
<br/><br/>
FORMAT: `Array.forEach (functionName)`
```JavaScript
/* Example of using `forEach` */

const array = [1,2,3,4];	// Declaring an array

function sum (n) {			// The function to perform on the array
	console.log(n * 2);		// This will print 2,4,6,8
}
``` 
### Adding to an array
To add an element to an array use `push (new_element)`
<br/><br/>
FORMAT: `array.push (new_element)`
```JavaScript
/* Example of adding to an array */

const array = [1,2,3,4]	// Declaring an array

array.push (5);			// Adds 5 to the array

/* ---------------------------------------------------------------------- */
/* Adding to a specified location in the array */

array[7] = 10;			// Array at index 7 will be value 10
						// All other indexes between 0-6 that are not filled will have type 'undefined'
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
<br/>
<a name = "f#">#</a>: [More on Anonymous Functions](https://www.javascripttutorial.net/javascript-anonymous-functions/)
<br/>
<a name = "f#">#</a>: [More on Anonymous Functions](https://www.w3schools.com/js/js_function_closures.asp)
<br/>
<a name ="f#">#</a>: [More On Labels](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/label)
<br/>
<a name ="f#">#</a>: [More On Arrays](https://www.w3schools.com/js/js_arrays.asp)

[err]: https://github.com/CS2613-FA2021/journal-entries-Elliot-Chin/wiki/Page-Not-Found