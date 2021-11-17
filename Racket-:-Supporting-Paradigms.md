# Programming  Paradigms
Racket is a dialect of Lisp and a descendant of the Scheme programming language.  

### Functional Programming <sup>[#](#f#)</sup>
In terms of functional programming, Racket treats functions, variables and numbers in a way very similar to math, which makes comprehending program behavior easier for novice programmers. It reinforces the math that students already learned in school. 

### Imperative Programming <sup>[#](#f#)</sup>
In Typed Racket, it supports mutable states, whereby it typically compute by repeatedly modifying or mutating values and variables. Although Racket does support this type of paradigm, its deemphasized as it is usually used for its functional programming paradigm. 

### Logic Programming <sup>[#](#f#)</sup>
This type of paradigm is based on formal logic. The code is written in the form of clauses. In Racket, it is an embedding of Prolog-style logic programming. It allows the usage of Prolog-style and conventional Racket code fragments to work alongside each other. 

### Meta Programming <sup>[#](#f#)</sup>
Metaprogramming is a programming technique that allows computer programs to treat other programs as data. This allows programmers to reduce minimize the lines of code needed and reduce development time. Racket allows robust macros with syntax-parse and syntax classes. 

### Modular Programming <sup>[#](#f#)</sup>
A type of software design technique that emphasizes on separating functionalities of a program in to independent, interchangeable modules that contains all the necessary functions or methods. In Racket, you are allowed to "import" other modules by using the `require` keyword. 

### Object-Oriented Programming <sup>[#](#f#)</sup>
A type of programming model that organizes software design around data, or objects, rather than functions and logic. Racket supports the ability to create classes, with a collection of fields, methods, values and expressions and so on. Initialization of the variables are bound to the initialization arguments.

### Reflective Programming <sup>[#](#f#)</sup>
Reflective programming is the ability for a process to examine, introspect, and modify its own structure and behavior. Racket is a dynamic language, that allows facilities for loading, compiling and even constructing new code at run time. 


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

Racket is a pass by value as it is mainly a functional programming language, which usually passes parameters by value and not reference. 


---
# References

<a name="f#">#</a>  : [Functional Programming](https://bootstrapworld.org/blog/software/FunctionalLanguages.shtml "More On Racket Functional Programming")
<br/>

<a name="f#">#</a>  : [Imperative Programming](http://people.cs.uchicago.edu/~adamshaw/cmsc15100-2017/typed-racket-guide/part-11.html "More On Racket Imperative Programming")
<br/>

<a name="f#">#</a>  : [Logic Programming](https://docs.racket-lang.org/racklog/ "More On Racket Logic Programming")
<br/>

<a name="f#">#</a>  : [Meta Programming](https://docs.racket-lang.org/syntax/stxparse-intro.html "More On Racket Meta Programming")
<br/>

<a name="f#">#</a>  : [Modular Programming](https://docs.racket-lang.org/guide/module-basics.html "More On Racket Modular Programming")
<br/>

<a name="f#">#</a>  : [Object Oriented Programming](https://docs.racket-lang.org/reference/mzlib_class.html "More On Racket Object Oriented Programming")
<br/>

<a name="f#">#</a>  : [Reflective Programming](https://docs.racket-lang.org/guide/reflection.html "More On Racket Reflective Programming")
<br/>