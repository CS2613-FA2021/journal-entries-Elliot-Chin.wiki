# Programming  Paradigms
Javascript supports both object-oriented programming with first-class functions as well as functional programming. 

### Object-Oriented Programming Paradigm (OOP) <sup>[1](#f1)</sup>
An object is considered to be an instance which contains both data and methods to modify the data. JavaScript supports a special kind of OOP known as prototypal inheritance.

### Functional Programming <sup>[2](#f2)</sup>
Functional programming paradigm is writing code using functions. These functions will take input which are known as arguments and display the results based on the input. It does not allow mutation of objects. 

### Procedural Programming Paradigm <sup>[3](#f3)</sup>

This is a subtype of imperative programming, which executes structured statements as procedures (also known as functions). JavaScript allows the creation of code in logical blocks, consisting of groups of instructions, and can be invoked from other places in the code.

## Pass By Reference || Pass By Value <sup>[4](#f4)</sup>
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

In JavaScript all arguments are always passed by value <sup>[4](#f4)</sup>. It will copy the values from the passing variable into the arguments within the function. Changes made to the value within the function will not affect the variables that were passed in. 

```JavaScript
/* Example of passing Primitive Type values */

//a function that returns the square of the number passed in
function f(n) { return n * n; }

var n = 10;
console.log(n);		// this will print 10 since n is not modifed
console.log(f(n));	// a copy of 10 is passed into the function to be modifed
```

> :bulb: However, when dealing with objects, JavaScript passes the reference instead of the value, and changes made within the function will be reflected outside of the function.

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

<a name="f1">1</a>  : [Object Oriented Programming (OOP)](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object-oriented_JS "More On JavaScript Object Oriented Programming")
<br/>

<a name="f2">2</a>  : [Functional Programming](https://blog.bitsrc.io/functional-programming-in-javascript-how-and-why-94e7a97343b "More On JavaScript Functional Programming")
<br/>

<a name = "f4">4</a> : [Procedural Programming](https://deepsource.io/glossary/procedural-programming/ "More on Procedural Programming")
<br>

<a name = "f4">4</a> : [JavaScript Pass By Value](https://www.javascripttutorial.net/javascript-pass-by-value/ "More on Pass By Value")

[err]: https://github.com/CS2613-FA2021/journal-entries-Elliot-Chin/wiki/Page-Not-Found