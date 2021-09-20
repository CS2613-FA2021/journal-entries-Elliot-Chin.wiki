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

# References
<a name="f6">6</a>  : [Modules](https://docs.python.org/3/py-modindex.html "More On Modules")
<br/>
<a name="f7">7</a>  : [Pytest](https://docs.pytest.org/en/6.2.x/ "More On Pytest")
<br/>
