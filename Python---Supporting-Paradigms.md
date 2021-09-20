## Programming Paradigms <sup>[8](#f8)</sup>
Python supports four main programming paradigms, including imperative, functional, procedural and object oriented.
### Imperative Programming Paradigm
Uses a imperative mood of natural language to express directions. Each command is executed in a step-by-step manner, making direct changes to the state of the program. Python interpreter does exactly so, where it interprets line by line and changes the state of a variable. 
### Functional Programming Paradigm
This programming paradigm promotes stateless functions. Python is said to be an impure functional language due to the fact that it is possible to maintain their state. 
### Procedural Programming Paradigm
This is a subtype of imperative programming, which executes structured statements as procedures (also known as functions). Python allows the creation of code in the form of code libraries, and having the ability to import modules to use the functions within them. 
### Object-Oriented Programming Paradigm
An object is considered to be an instance which contains both data and methods to modify the data.  Python enables the user to create classes, with a constructor and methods within the class to modify and instantiate the object. 

## Passed By Value || Passed By Reference <sup>[9](#f9)</sup>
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

Python is a `Pass by Value` language, but not for object as object are a `Pass by Reference`. If a class is created then it passes by reference (referencing the same address in memory) but with primitive values it passes a copy of the values instead.

---

# References
<a name="f8">8</a>  : [Programming Paradigms](https://opensource.com/article/19/10/python-programming-paradigms "More On Programming Paradigms")
<br/>
<a name="f9">9</a>  : [Passed By `Reference` VS Passed By `Value`](https://www.educative.io/edpresso/pass-by-value-vs-pass-by-reference "More on Passed By Value VS Passed By Reference")
<br/>
