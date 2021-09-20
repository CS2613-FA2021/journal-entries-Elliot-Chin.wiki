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