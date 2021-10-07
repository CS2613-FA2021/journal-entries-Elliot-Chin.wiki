## Data Types 
### Primitive Type
* `Boolean` : Returns a true | false value
* `Null` : Only a null value
* `Undefined` : When a variable has not been assigned any value the type is `undefined`
* `Number` : Any numbers between [2^53^ - 1, 2^53^ - 1]
* `BigInt` : Is another type of number, but when the value exceeds `Number.MAX_INTEGER` 
* `String` : A sequence of characters and or integers
* `Symbol` : Returns a `symbol` data type value, often used to add unique property keys <sup>[#](#f#)</sup>

### Objects <sup>[#](#f#)</sup>
Objects in JavaScript can be seen as a collection of data properties. These property values can be of any data type, and can be added and removed. These properties are identified using key values, which can be either a `symbol` or a `String` data type. 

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
---
# References
<a name = "f#">#</a> : [More On JavaScript Data Types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
<br/>
<a name = "f#">#</a>: [More On Symbol Data Type](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol)
<br/>
<a name = "f#">#</a>: [More On Variables](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Variables)
<br/>


[err]: https://github.com/CS2613-FA2021/journal-entries-Elliot-Chin/wiki/Page-Not-Found