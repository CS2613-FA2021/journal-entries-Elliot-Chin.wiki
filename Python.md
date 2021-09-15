# Python 
[//]: # (Last Edit S: 8:59AM 15/09/2021)
[//]: # (Last Edit E: )

## Getting Started
### Saving a python file
  > Save a file with the extension **'.py'**.
```python
  FileName.py
```


[//]: # (SEPERATOR ---------------------------------------------------------------------------------------------------------------------)

## Syntax
### Python Indentation
  > Marks the beginning of a code line
```Python
 if 1 < 2:
     print('2 is greater than 1')
```

### Python Comments
  > Use **"#"** for a single line comment
  > Use **'''** or **"""** to start a multiline comment and end it with the same syntax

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


[//]: # (SEPERATOR ---------------------------------------------------------------------------------------------------------------------)
## Variables
### Python Variables
  > Just type in **'variableName'** followed by the **value** to assign to it
  >> 💡 Hint: String can be input with single quotes **('This is a string')** or double quotes **("This is also a string")**
```Python
 variableName = 1          # the variableName is now type int (Integer)
 variableName = 'String'   # the variableName is now type str (String)
```
### Python Casting Types
  > to cast a type, just do the **'type'** with **'(valueToBeCasted)'**
  >> 💡 Hint: variable names are case sensitive, **'A = 1'** does NOT equal **'a = 1'**, its 2 different variables
```Python
 variableName = str(1)     # variableName is now type string with the value '1'
 variableName = float(1)   # variableName is now type float with the value '1.0'
```

### Printing Type of Variable
  > To get the type of the variable, do **'type(variableName)'**
```Python
 intVariable = 5
 strVariable = 'this is a string'
 print(type(intVariable))  # PRINTS: '<class 'int'>'
 print(type(strVariable))  # PRINTS: '<class 'str'>'
```

### Multiple Variables and Values
  > To assign multiple variables to multiple values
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

### Output Variables
  > To print the variables, do **'print(variableName')**
  >> 💡 Hint: To print concatenate different types of variables, you need to type cast them else it would give an **ERROR**
```Python
  strVariable = 'This is a string'
  intVariable = 10
  
  print(strVariable)                      # PRINTS: This is a string
  print(intVariable)                      # PRINTS: 10
  print(strVariable + intVariable)        # this will print an error message
  print(strVariable + str(intVariable))   # PRINTS: This is a string10
 ```
 > To use a global variable, you need to specify its a global variable with the keyword **'global'**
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
[//]: # (SEPERATOR ---------------------------------------------------------------------------------------------------------------------)
## Conditional Statements
### Python If...Else statement
  > Depending on the conditions given, it will make a decision
  >> 💡 Hint: if the condition statement does nothing, you can add the keyword **'pass'** to avoid getting an ERROR
```Python
  if 1 > 2:                                  # if 1 is greater than 2, then it will print 'Yes', else it will print 'No'
      print ('Yes')
  else:
      print('No')
```
 > Multiple conditions (and | or | not)
```Python
  if 1 > 2 and 2 > 3:                        # if 1 is greater than 2 AND 2 is greater than 3, print 'Yes', else it will print 'No'
      print('Yes')     
  else:
      print('No')  
# ----------------------------------------------------------------------------------------------------------------------------------------------------
  if 1 > 2 or 3 < 2:                         # if 1 is greater than 2 OR 3 is greater than 2, print 'Yes', else it will print 'No'
      print('Yes')
  else:
      print('No')
# ----------------------------------------------------------------------------------------------------------------------------------------------------
  if not 1 > 2:                              # if 1 is NOT greater than 2, print 'No', else it will print 'Yes'            
      print ('No')
  else:
      print('Yes')
# ----------------------------------------------------------------------------------------------------------------------------------------------------
  if 1 > 2:                                  # if 1 is greater than 2, print 'No', else IF 2 greater than 1, print 'Yes', else print 'Not sure'
     print ('No')
  elif 2 > 1:
     print ('Yes')
  else:
     print('Not sure')
# ----------------------------------------------------------------------------------------------------------------------------------------------------
  print('Yes') if 1 > 2 else print('No')    # a single line of if...else
                                            # [to do if condition is true] if [condition to meet] else [to do if condition is false]
# ----------------------------------------------------------------------------------------------------------------------------------------------------
  if 1 > 2:                                 # if condition is true, it does nothing, else print 'No'
      pass
  else:          
      print('No')
```
  > Nested if...else statements
```Python
  if 1 > 2:                                  # this is similar to AND 
      if 2 > 3:
          print('Yes')
```

[//]: # (SEPERATOR ---------------------------------------------------------------------------------------------------------------------)
## Loops
### While loop
  > while [condition] keep doing something
```Python
  while (True):                                    # keep looping until condition become false (which in this case it does not)
    print('Keep looping')
```

### For loop
  > for [condition] do something
```Python
  for i in range (10):                             # for i starting from 0 up to 9 || range (inclusive start, exclusive stop, optional stepSize)
      print(i)                                     # this loop will print starting form 0 and stop at 9

```
 
  

