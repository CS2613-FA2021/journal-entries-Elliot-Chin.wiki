# Under The Hood

## Prototypal Inheritance <sup>[1](#f1)</sup>

Prototypal inheritance is the ability to have an object without a class. This type of inheritance is known as prototypal delegation. It also allows objects to refer to other objects properties, and add new properties to objects through the constructor 

```JavaScript
/* Example of prototypal inheritance without classes */

function ParentClassName (constructor_parameters) {
	this.variable = constructor_parameters;
	
	//This function within the constructor can be used by every child class
	this.functionName = function (new_parameters) {
		this.variable = new_parameters;
	}
function ChildClassName (constructor_parameters, child_parameters) {
	ParentClassName.call(constructor_parameters);
	
	//This new_variable can only be seen within the child class	
	this.new_variable = child_parameters;
	}
/* -------------------------------------------------------------------- */

/* Another way to inherit from a superclass */

//Human is the superclass
let  Human = {
	name :"John",
	scream() {
		console.log( this.name + ' is screaming');
	}
};

//Employee is the subclass
let  Employee = {
	emp_num :  123,
	//inheriting the functions within Human class
	__proto__:  Human
};

Employee.scream(); //this will print 'John is screaming'
```
## First-class Functions <sup>[2](#f2)</sup>
First-class functions is when the programming language allows a function to be treated as any other variable, and can be passed as an argument to other functions or returned by another function.

```JavaScript
/* Example uses of First-Class Functions */

/* Assigning a function to a variable */
const func = function() {
	console.log("This is a function");
}
func(); //this will perform the function body and print "This is a function"

/*------------------------------------------------------------------------*/

/* Function to be used as an argument */
function func1() {
	return "Hello";
}

/* This function takes in a function argument */
function func2(function_args, args2) {
	console.log(function_args() + " " + args2);
}

/* This passes the function in as a parameter */
func2(func1, "Argument 2"); //this will print "Hello Argument 2"

/*------------------------------------------------------------------------*/

/* Function that returns a function */
function func1() {
	return function() {
		console.log("This function is returned within another fucntion");
	}
}

/* this variable takes in the function */
const variable = func1();
variable(); //this will execute code in the body of the function in func1
```

## Function Closures <sup>[3](#f3)</sup>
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

## Function : setTimeout
Allows a function to be executed after a delay. use function `setTimeout()`.
<br>
FORMAT: `setTimeout (function, delay_ms)`

```JavaScript
setTimeout (func, 2000);

function func () {
	console.log("This was excuted after a 2 second delay");
}
```

## Function : Promise <sup>[4](#f4)</sup>
A promise is an object that represents the eventual completion or failure of an asynchronous operation and the results. 
```JavaScript
/* Example of using a promise */

function resolveAfterDelay() {
	return new Promise(resolve => {
		setTimeout(() => {
			reject("done");
		},1500);
	});
}

async function asyncCall() {
	console.log("Waiting..."); // this gets printed while the delay above happens
	const res = await resolveAfterDelay();
	console.log(res);
}
```
## Memory Management
### Garbage Collection <sup>[5](#f5)</sup>
Javascript automatically allocates the required spaces in memory when objects are created and frees them when its not in use (_garbage collection_). 

* __Mark and Sweep Algorithm__ <sup>[5](#f5)</sup>
  * A garbage collection algorithm that collects any _unreachable_ objects in memory, rather than just clearing objects that  _not_ have a reference to it. 
  * This ignores objects that references each other (_circular references_) as it is 'unreachable' in the memory.
<br/>

### Limitations <sup>[5](#f5)</sup>
* __Circular References__ <sup>[5](#f5)</sup> <sup>[6](#f6)</sup>
  * when two objects are created and referenced to each other, even if it is not used anywhere in the code, it does not get garbage collected as it the objects has at least 1 reference to them. This could lead to a memory leak.



	




---

# References

<a name="f1">1</a>  : [Prototypal Inheritance](https://www.educative.io/blog/understanding-and-using-prototypal-inheritance-in-javascript "More On Prototypal Inheritance")
<br/>

<a name="f2">2</a>  : [First-Class Functions](https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function "More On JavaScript First-Class Functions")
<br/>

<a name = "f3">3</a>: [Function Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise "More on Promise Functions")
<br/>

<a name = "f4">4</a>: [Function Closures](https://www.w3schools.com/js/js_function_closures.asp "More On Function Closures")
<br/>

<a name = "f5">5</a>: [Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management "More on Memory Management")
<br/>

<a name = "f6">6</a>: [Circular References](https://www.akinjide.me/2018/circular-reference-in-javascript/ "More on Circular References")