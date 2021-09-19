


# Syntax and Semantics

## Data Types <sup>[1](#f1)</sup>
* str   (String)
* int   (Integer)
* chr   (character)
* float (decimal number)
* list  (list)
* dict  (dictionary)

## Operators <sup>[2](#f2)</sup>
### Arithmetic Operators 
* `+` : to add <br/>
* `-` : to minus <br/>
* `*` : to multiply<br/>
* `/` : to divide<br/>

### Logical Operators 
* `and` : returns true if both statements are true <br/>
* `or ` : returns true if at least one of the statements is true <br/>
* `not` : returns true if the statement is false and vice versa <br/>

### Membership Operators <br/>
* `in` : returns true if a specified value is present in a sequence<br/> 
* `not in` : returns true if a specified value is **not** present in a sequence 

## Comments
Use `"#"` for a single line comment

Use `'''` or `"""` to start a multiline comment and end it with the same syntax
```Python
# This is a single line comment
'''
This is a block of comments with multiple lines
you can write as much down here
as long as you remember to close it with the same syntax
'''
"""
Another type of multiple line comment
same as the example above
"""
```

## Variables
### Variables
To create a variable, do `'variableName'` followed by `=` and the `value` to assign to it
> 💡 String can be created with single quotes `'This is a string'` or double quotes `"This is also a string"`

FORMAT: `variableName = value_to_assign`
```Python
 variableName = 1          # the variableName is now type int (Integer)
 variableName = 'String'   # the variableName is now type str (String)
 variableName = "String"   # the variableName is now type str (String)
```

### Casting Types
To cast a type, just do the `'type'` with `'(valueToBeCasted)'`
> 💡 variable names are case sensitive, `'A = 1'` does **NOT** equal `'a = 1'`, its 2 different variables 

FORMAT: `typeToCast(valueToBeCasted)`
```Python
 variableName = str(1)     # variableName is now type string with the value '1'
 variableName = float(1)   # variableName is now type float with the value '1.0'
```

### Printing Type of Variable
To get the type of the variable, use the keyword `type`

FORMAT: `type(variableTocheck)`
```Python
 intVariable = 5
 strVariable = 'this is a string'
 print(type(intVariable))  # PRINTS: '<class 'int'>'
 print(type(strVariable))  # PRINTS: '<class 'str'>'
```

### Assigning Multiple Variables and Values
To assign multiple values to multiple variables

FORMAT: `variable_name_1, variable_name_2 = variable_name_1_value, variable_name_2_value`

To assign a single value to multiple variables

FORMAT: `variable_name_1, variable_name_2 = value_for_all_variables`
```Python
 variable1, variable2, variable3 = 1, 2, 3
'''
In the example above, each variable holds a different value
variable1 = 1
variable2 = 2
variable3 = 3
'''

 variable1, variable2, variable3 = 10
'''
In this example, it assigns the value to all three variables
variable1 = 10
variable2 = 10
variable3 = 10
'''
```
### Output 
 To output variables, do `print(variableName)`
 >💡 To concatenate different types of variables, you need to type cast them else it would give an **ERROR**

 FORMAT: `print(stuff_to_show)`
```Python
 strVariable = 'This is a string'
 intVariable = 10
 
 print(strVariable)                      # PRINTS: This is a string
 print(intVariable)                      # PRINTS: 10
 print(strVariable + intVariable)        # this will print an error message
 print(strVariable + str(intVariable))   # PRINTS: This is a string10
```

 To use a global variable, you need to specify its a global variable with the keyword `global`
 ```Python
 globalVariable = 'global variable'
 
 def f1():
     globalVariable = 'new text'                      # this line creates a LOCAL variable with the same name as the global globalVariable
     return globalVariable                            # this only returns the local variable, not the global variable

 def f2():
     global globalVariable                            # this line tells the function that the 'globalVariable' is referring to the global globalVariable
       
     globalVariable = 'edit global variable'          # this edits the global globalVariable, its NOT a local variable
     return globalVariable                            # this will return the global globaVvariable

 print(f1())                                          # PRINTS: new text
 print(globalVariable)                                # PRINTS: global variable
 print(f2())                                          # PRINTS: edit global variable
 print(globalVariable)                                # PRINTS: edit global variable
 ```


## Functions
### Defining a function
 To create a function, use the keyword `def` followed by the function name with parenthesis for parameters
 
 FORMAT: `def [functionName] (parameters)`
 ```Python
 def function():            # this creates a function called function that takes no arguments 
     print('Hello World!')
 # -------------------------------------------------------------------------------------------
 def function(parameter):   # this function takes in a parameter and returns it
     return parameter
```
### Lambda functions  <sup>[3](#f3)</sup>
An anonymous function that can take in multiple arguements but can only have a single expression
To create a lambda function, use the keyword `lambda` followed by the arguments, then the expression

FORMAT: `functionName = lambda arguments : expression`
```Python
function = lambda x : x    # this will return whatever value is in x
 
(lambda x : x) (2)        # adding a bracket after the lambda function basically adds the bracket after the function as the parameters

(lambda x,y : x + y) (2,3)   # this will return 5, since the expression is 2 (x) + 3 (y)
```

## Conditional Statements
### If...Else statement
Depending on the conditions given, it will make a decision on which body of code to perform
> 💡 If the condition statement is supposed to do nothing, you can add the keyword `pass` to avoid getting an **ERROR**

FORMAT: `if [condition = True] do_something else do_something_else`

FORMAT: `do_something if [condition = True] else do_something_else`
```Python
if 1 > 2:                   # if 1 is greater than 2, then it will print 'Yes', else it will print 'No'
    print ('Yes')
else:
    print('No')
```
Multiple conditions [`and` or `or` or `not`]

FORMAT: `if [condition1 = True] and [condition2 = True] do_something else do_something_else`
```Python
if 1 > 2 and 2 > 3:                     # if 1 is greater than 2 AND 2 is greater than 3, print 'Yes', else it will print 'No'
    print('Yes')     
else:
    print('No')  
# ------------------------------------------------------------------------------------------
if 1 > 2 or 3 < 2:                      # if 1 is greater than 2 OR 3 is greater than 2, print 'Yes', else it will print 'No'
    print('Yes')
else:
    print('No')
# ------------------------------------------------------------------------------------------
if not 1 > 2:                           # if 1 is NOT greater than 2, print 'No', else it will print 'Yes'            
    print ('No')
else:
    print('Yes')
# --------------------------------------------------------------------------------------------
if 1 > 2:                               # if 1 is greater than 2, print 'No', else IF 2 greater than 1, print 'Yes', else print 'Not sure'
    print ('No')
elif 2 > 1:
    print ('Yes')
else:
    print('Not sure')
# --------------------------------------------------------------------------------------------
print('Yes') if 1 > 2 else print('No')  # a single line of if...else
                                        # [to do if condition is true] if [condition to meet] else [to do if condition is false]
# ------------------------------------------------------------------------------------------
if 1 > 2:                               # if condition is true, it does nothing, else print 'No'
    pass
else:          
    print('No')
```
 Nested `if...else` statements
```Python
if 1 > 2:                               # this is similar to AND 
    if 2 > 3:
        print('Yes')
    else:
        print('No (inside)')
else:
    print('No (outside)')
```

[//]: # (SEPERATOR ---------------------------------------------------------------------------------------------------------------------)
## Loops
### While loop
`while` condition is true, keep looping

FORMAT: `while (condition = True): do_something`
```Python
while (True):                                     # keep looping until condition become false, which in this case it does not)
    print('Keep looping')
    print("I din't say stop")
```
Single line `while` loop 
```Python
while(True): print('Keep looping')                # similar to the example above
```

### For loop
`for` as long as the condition is `true`, keep looping

FORMAT: `for variable in range (inclusive_start, exclusive_stop, optional_step_size): do something`
```Python
for i in range (10):                              # for i starting from 0 up to 9 || range (inclusive start, exclusive stop, optional stepSize)
    print(i)                                      # this loop will print starting form 0 and stop at 9
 ```
Single line `for` loops
```Python
numberList = [1,2,3,4,5]                          # creates a list with values {1,2,3,4,5}
multipleOfTwo = [n * 2 for n in numberList]       # multiples each value in numberList by 2, and puts it into a new list [multipleOfTwo]
```
Single line `for` loops with conditional statement

FORMAT: `variableName = [variable for variable in list if [condition = True]]`
```Python
numberList = [1,2,3,4,5]                          # creates a list with values {1,2,3,4,5}
greaterThan3 = [n for n in numberList if n > 2]   # adds any number in numberList that is greater than 2 into a new list [greaterThan3]
```

## Sequences
A sequence in Python is a generic term that refers to an ordered set of data that the order of our input is the same as when we access them.

### Sequence Operations <sup>[4](#f4)</sup>
* `+` : Used for concatenating two sequences of the same type together
* `*` : Used for concatenating *n* times of a sequence of the same type together
* `in` : membership testing , to check if an element is *in* a sequence

### Indexing Sequence <sup>[4](#f4)</sup>
To get a certain element in a sequence based on the index
> :bulb: If the index entered is > 0, it will start from the end of the sequence instead 

FORMAT: `sequenceName[index]` 
```Python
sequence = [1,2,3,4,5]
sequence [1]  #returns element at index [1] = 2
sequence [-2] #returns element at index [len(sequence) - 1] = 4
sequence [5]  #gives an ERROR
sequence [-5] #gives an ERROR
```

### Slicing Sequence <sup>[4](#f4)</sup>
To take a subsequence from a sequence, you can do it by slicing

FORMAT: `sequenceName[inclusive_start : exclusive_end]`
```Python
sequence = [1,2,3,4,5]
sequence [1:3]   #returns 2,3,4
sequence [3:]    # returns 3,4,5 (leaving empty means go to the end)
sequence [:2]    # returns 1,2,3 (leaving empty means start from start)
```


### String <sup>[5](#f5)</sup>
Strings are considered a immutable sequence data type in Python
```Python
#Different Versions of a String
string1 = 'This is a string'
string2 = "This is also a string"
string3 = '''This is a comment but if its assigned to a variable its a string'''
string4 = """This is also a comment unless assigned to a variable"""
```
### List <sup>[5](#f5)</sup>
 List objects are mutable, allowing the you to rebind / slice them. They can also hold different data types in each element.

 FORMAT: `listName = [list_item_1, list_item_2]`
 ```Python
 #Example of creating a List
 lst = [1,2,3,4,5]
 lst = ['this', 1, 3.4, "aa"]   # this is allowed in Python
 ```
 
### Tuple <sup>[5](#f5)</sup>
Tuple objects are immutable. They do not have their own unique methods, only some special methods.

FORMAT : `tuppleName = (tupple_item_1, tupple_item_2)`
```Python
#Example of creating a tuple
tupple = (1,2,3,4,5)
tupple = (1, 'that', "this", 4.3)   # this is allowed in Python
```

### Dictionary <sup>[5](#f5)</sup>
Dictionaries store data in pairs in this format `key:value`

FORMAT: `dictionaryName = {key1 : value1, key2 : value2}`
```Python
#Example of creating a dictionary
dictionary = {
"Key1" : "value1", 
     2 : "value2",   # the key for this value2 is just the int 2
"Key3" : 3           # the value for the key "Key3" is int 3
} 
```

 

---

[//]: # (SEPERATOR ---------------------------------------------------------------------------------------------------------------------)
# Data Structure & Libraries
## Objects

### Modules <sup>[6](#f6)</sup>
Could be thought of as a library of codes. Functions created in different modules can be imported into other modules. Each module can contain executable statements as well as functions to be used.

FORMAT: `import module_name`
```Python
import moduleName
```
To import specific functions from a module, use the keyword `from`

 FORMAT: `from moduleName import functionName`
```Python
from moduleName import functionName
```
To replace the name of the module, use the keyword `as`

FORMAT: `import moduleName as newName`
```Python
import moduleName as a
a.function()             # to use the functions in moduleName, use 'a' to call the functions
```

### Class
To create a class, use the `class` keyword.

Creating a `class`: 
```Python
class Example:
    localVariable = 'String'            # this creates a local variable called 'localVariable'

    def __init__(self, text):           # This is the constructor of the class
        self.text = text                # sets the local variable 'text' as whatever was input in 'text' parameter

    def getText(self):                  # a function to print the 'text' entered when the object is created
        return self.text          
 ```
Using the class in the main method:
> 💡 You can import a class by doing `import [className] as [substitute_name_to_call_class]`
>
> 💡 You can call class variables by doing `className.variableName` or `objectName.variableName` (similar to making reference to public variable)

```Python
from Example import Example as E       
def main():
    example = Example('Hello World')        # same function as the line below this, it will create a 'Example' object
    example1 = E('Hello World!')
    
    print(E.localVariable)                  # this will print 'String'
    print(example.getText())                # this will print 'Hello World!' 

if __name__ == '__main__':              # to run the main function straight away
    main()
```
[//]: # (https://realpython.com/python-main-function/ <<< RESOURCE for main function)

### Inheritance
To inherit from a parent class, input the parent class name in the child class parenthesis

FORMAT: `class ClassName(Parent_Class_Name)`

Creating `Parent Class`:
```Python
class Parent():
    def __init__(self, name):             # constructor for parent class
        self.name = name
   
    def getName(self):                    # a method for the parent class
        return self.name
```
Creating `Child Class`: (inherits methods from `Parent Class`)
> 💡 When using functions from a class, if the class function does not have `self` in the parameter, it is a static function
```Python
from Parent import Parent

class Child(Parent):                        
    def __init__(self, name):             # a constructor for the child class
        super().__init__(name)            # using the 'super() keyword it passes the variables to the parent class
    
    def scream(self):                     # function only seen by the Child class
        print('AHHHHH i am an annoying child :)')
        
    def cry():                            # a static method only seen by the Child class
        print('My eyes are sweating')     
```
Using the classes in the `main` function:
```Python
from Child import Child as C

def main(): 
    child = C('Annoying Child')          # create a child object
    
    print(child.getName())               # prints 'Annoying Child'
    print(child.scream())                # prints 'AHHHHH i am an annoying child :)'

    print(C.cry())                       # prints 'My eyes are sweating'

if __name__ == '__main__':
    main()
```
## Testing
### Pytest <sup>[7](#f7)</sup>
It is a framework that allows users to perform small test on their written code to ensure its functioning as expected.

### Pytest Output
* `.` : shows that the test has passed and is successful
* `F` : shows that the test has failed
* `E` : shows that the test raised an exception
```Python
#Example of using Pytest
def function (x) :
    return x + 1

def test_answer (x) : 
    assert function (5) == 6    # this will pass the test
``` 

---
# Supporting Paradigms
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
# Under The Hood
## Variables <sup>[10](#f10)</sup>
### Assigning single variable
In python, each variable is dynamic. The data type of a variable is known at the run-time and it may be assigned a value of a type and can be re-assigned a different type later. This is allowed because all data in a Python program is an object of a certain type or class. When an object is assigned to a variable, it makes a reference to the object by using its name, and the data is stored within the object itself. 

###  Assigning multiple variables
If a new variable is assigned another variable that was previously created, the new variable will have a reference to the object that the previous variable holds. It does not create another object. However, if the value for the new variable is changed, Python will then create a new object with the new value in the object and a new reference made from the variable to the object holding the new value. 

## Memory Management <sup>[11](#f11)</sup>
 Most of Python's memory management is done by the Python Memory Manager, which deals with different types of dynamic storage management aspects, such as sharing, segmentation, pre-allocation or caching. 
 
 ### Garbage Collection <sup>[12](#f12)</sup>
 As previously mentioned, each variable is tied to an object. Assume we have a variable `variable1` that holds the value `5`. if we were to assign a new value to <br/>`variable1 = 10`, the reference to the object holding the value `5` will be lost. If the count of references to an object reaches 0, Python automatically reclaims the allocated memory used and uses it for something else. 

### Static Memory Allocation
When memory is allocated at the time of compilation. A `stack` is used for implementing static allocations, and memory cannot be reused in this case. 

### Dynamic Memory Allocation
When memory is allocated during runtime. A `heap` is used for implementing dynamic allocations, whereby memory can be freed and reused. Since everything inside Python is an object, memory is allocated dynamically. When an object is not referenced anymore, the Python Memory Manager will automatically reclaim the allocated space. 

## Interfacing with Other Languages <sup>[13](#f13)</sup>
Python app development uses Python's REST API or FFI (Foreign Language Interface) for binding other languages together with Python. Python also has the ability to integrate with existing technologies, to enable two different teams with different familiarities of different languages to work together parallelly. 
Examples of using Python with other languages:
* Pyrex <sup>[14](#f14)</sup>
	* enables users to write Python code with using C data types. 
* Jython <sup>[15](#f15)</sup>
	* enables users to implement Python code in Java
* LunaticPython <sup>[16](#f16)</sup>
	* Allows Python and Lua to intercommunicate
* A Longer List of Languages that works with Python <sup>[17](#f17)</sup>

---
# References
<a name="f1">1</a>  : [DataTypes](https://docs.python.org/3/library/datatypes.html "More On Data Types")
<br/>
<a name="f2">2</a>  : [Operators](https://www.w3schools.com/python/python_operators.asp "More On Operators")
<br/>
<a name="f3">3</a>  : [Lambda Functions](https://www.w3schools.com/python/python_lambda.asp "More On Lambda Functions")
<br/>
<a name="f4">4</a> : [Sequence Methods](https://www.oreilly.com/library/view/python-in-a/0596100469/ch04s06.html "More on Sequence Operations, Indexing, and Slicing")
<br/>
<a name="f5">5</a> : [Sequence Types](https://techvidvan.com/tutorials/python-sequences/#:~:text=Python%20supports%20six%20different%20types,byte%20arrays%2C%20and%20range%20objects "More on Sequence Types")
<br/>
<a name="f6">6</a>  : [Modules](https://docs.python.org/3/py-modindex.html "More On Modules")
<br/>
<a name="f7">7</a>  : [Pytest](https://docs.pytest.org/en/6.2.x/ "More On Pytest")
<br/>
<a name="f8">8</a>  : [Programming Paradigms](https://opensource.com/article/19/10/python-programming-paradigms "More On Programming Paradigms")
<br/>
<a name="f9">9</a>  : [Passed By `Reference` VS Passed By `Value`](https://www.educative.io/edpresso/pass-by-value-vs-pass-by-reference "More on Passed By Value VS Passed By Reference")
<br/>
<a name="f10">10</a>  : [Python: Under The Hood [Variables]](https://www.geeksforgeeks.org/variables-under-the-hood-in-python/ "More on Under The Hood : Variables")
<br/>
<a name="f11">11</a>  : [Memory Management](https://towardsdatascience.com/memory-management-in-python-6bea0c8aecc9 "More about Memory Management In Python")
<br/>
<a name="f12">12</a>  : [Garbage Collection](https://www.geeksforgeeks.org/garbage-collection-python/ "More about Garbage Collection in Python")
<br/>
<a name="f13">13</a> : [Interfacing With Other Languages](https://wiki.python.org/moin/IntegratingPythonWithOtherLanguages "More on languages that can be used with Python")
<br/>
<a name="f14">14</a> : [Pyrex](https://wiki.python.org/moin/Pyrex "More on Pyrex")
<br/>
<a name='f15'>15</a> : [Jython](https://wiki.python.org/moin/Jython "More on Jython")
<br/>
<a name=f16>16</a> : [LunaticPython](http://labix.org/lunatic-python "More on LunaticPython")
<br/>
<a name=f17>17</a> : [More on languages Interfacing with Python](https://wiki.python.org/moin/IntegratingPythonWithOtherLanguages "More on languages Intefacingwith Python") 