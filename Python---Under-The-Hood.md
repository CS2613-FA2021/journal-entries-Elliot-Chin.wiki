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
# References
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
