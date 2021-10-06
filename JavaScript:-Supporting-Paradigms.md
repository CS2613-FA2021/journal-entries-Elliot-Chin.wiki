# Programming  Paradigms
Javascript supports both object-oriented programming with first-class functions as well as functional programming. 

### Object-Oriented Programming Paradigm (OOP)
An object is considered to be an instance which contains both data and methods to modify the data. JavaScript supports a special kind of OOP known as prototypal inheritance.


### Prototypal Inheritance <sup>[1](#f1)</sup>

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


### Functional Programming <sup>[2](#f2)</sup>
Functional programming paradigm is writing code using functions. These functions will take input which are known as arguments and display the results based on the input. It does not allow mutation of objects. 

### First-class Functions <sup>[3](#f3)</sup>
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

## Pass By Reference || Pass By Value <sup>[#](#f#)</sup>
> :bulb: When a function is called, all the arguments within a function are either passed by value or passed by reference. 

**Terminology**
* `Callee` : Function called by another function (caller)
* `Caller` : Function that calls another function (callee)
* `Actual Parameters` : values passed in the function call
* `Formal Parameters` : values received by the function

**Pass By Value**
* When a copy of the `actual parameter`'s values are made and is passed into the function call are two independent values. When the parameter of the `callee` is modified, the values in the `caller` is not.

**Pass By Reference**
* When a reference to the same argument is passed from the `callee` to the `caller`. Values that are modified in the `callee` will affect the values in the `caller` as they both references the same address in memory.

In JavaScript all arguments are always passed by value <sup>[4](#f#)</sup>. It will copy the values from the passing variable into the arguments within the function. Changes made to the value within the function will not affect the variables that were passed in. 

```JavaScript
/* Example of passing Primitive Type values */

//a function that returns the square of the number passed in
function f(n) { return n * n; }

var n = 10;
console.log(n);		// this will print 10 since n is not modifed
console.log(f(n));	// a copy of 10 is passed into the function to be modifed
```

> :bulb: However, with objects, JavaScript passes the reference instead of the value, and changes made within the function will be reflected outside of the function.

```JavaScript
/* Example of passing Objects */

function changeName(obj, newName) {
	obj.name = newName;			// this modifies the 'name' attribute of the object
}

var obj = {						// this creates an instance of an object
	name:"original name",		// this object has a single attribute 
}

console.log(obj.name);			// this prints "original name"
changeName(obj, "new name");	// this modifes the value of "name"
console.log(obj.name);			// this prints "new name"


```

---
# References
<a name="f1">1</a>  : [Prototypal Inheritance](https://www.educative.io/blog/understanding-and-using-prototypal-inheritance-in-javascript "More On Prototypal Inheritance")
<br/>
<a name="f2">2</a>  : [Functional Programming](https://blog.bitsrc.io/functional-programming-in-javascript-how-and-why-94e7a97343b "More On JavaScript Functional Programming")
<br/>
<a name="f3">3</a>  : [First-Class Functions](https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function "More On JavaScript First-Class Functions")
<br/>
<a name = "f4">4</a> : [More On JavaScript Pass By Value Information](https://www.javascripttutorial.net/javascript-pass-by-value/)

[err]: https://github.com/CS2613-FA2021/journal-entries-Elliot-Chin/wiki/Page-Not-Found