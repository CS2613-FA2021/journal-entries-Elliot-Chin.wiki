## Data Types <sup>[1](#f1)</sup>
* `Numeric Types` : Integer and floating-point data
* `Character` : individual characters
* `Strings` : a sequence of characters
* `Dates and Time` : a date and time data format
* `Tables` : Arrays in tabular form
* `Categorical Arrays` : Arrays of qualitative data with values from a finite set of discrete, nonnumeric data
* `Structures` : Arrays with named fields that can contain data of varying types and sizes

## Operators <sup>[2](#f2)</sup>
### Arithmetic Operators
* `+` : add
* `-` : subtract
* `*` : multiply
* `/` : matrix right division
* `\`: matrix left division
* `^` : matrix power

### Relational Operators
* `==` : equal to
* `~=`: not equal to
* `<` : less than
* `>` : more than

### Logical Operators
* `&` : logical AND
* `|` : logical OR
* `&&` : logical AND (with short-circuiting)
* `||` : logical OR (with short-circuiting)

## Special Characters
`@` : At Symbol : **Uses :**
*  Function handle construction and reference
* Calling super class methods

`...` : Ellipsis : **Uses : **
* Line continuation

`:` : Colon : **Uses : **
* Vector Creation
* Indexing
* For-loop iteration

## Comments <sup>[3](#f3)</sup>
### In-line and block comments
To make an inline comment, use the keyword : `%`. To make a block comment use `%{` and `%}`.
<br>
FORMAT : `% comment here`
<br>
FORMAT : `%{ block comment here }%`
```matlab
% Example of a comment

%{
Example 
of a 
block comment
%}
```

## Variables <sup>[4](#f4)</sup>
Matlab variable declaration does not require the type to be specified in front of it. 
<br>
FORMAT : `variable_name = value_to_store`
```matlab
% Example of declaring a variable
x = 5.71;	% x = double type holding the value of 5.71
A = [1 2 3;	% A = a matrix in this format 
	4 5 6;
	7 8 9];
```

## Functions <sup>[5](#f5)</sup>
Functions contain one or more sequential commands that can accept n number of parameters and returns an output. Use the keyword `fucntion`
<br>
Format : `function variable_to_return = function_name(parameters)`
```matlab
% Example of creating a function

average (4, 2) % This will return 2

function toReturn = average(n1, n2)
	toReturn = n1 / n2;
end
``` 

## Conditional Statements <sup>[6](#f6)</sup>
### If...Else
Conditional statements in matlab are similar to other languages, using the keywords `if`, `elseif` , or `else`
<br>
FORMAT : `if condition1 elseif condition2 else condition3`
```matlab
% Example of a conditional statement

x = 10;		% sets x  = 10

if x > 2
	disp ("yes")
elseif x < 2
	disp ("no")
else
	disp("not sure")
end

% This will print 'yes'
```

### Switch statements 
Switch statements functions the same as an if-else statement, but looks cleaner. 
<br>
FORMAT : `switch condition_to_match`

```matlab
% Example of creating a switch statement
x = 5
switch x
	case 1
		disp ("x = 1")
	case 2
		disp ("x = 2")
	otherwise
		disp ("x = unknown")
end

% This will print "unknown" since none of the cases match
```

## Loops 
### for loop <sup>[7](#f7)</sup>
For loop are declared using the keyword `for` to perform an instruction multiple times. 
<br>
FORMAT : `for variable = start:end`
```matlab
% Example of a for loop
x = 10

for i = 1:x	 % for i from 1 up to 10 (inclusive)
	disp(i)
end
```

### while loop <sup>[8](#f8)</sup>
Similar to for loop, but uses the keyword `while` to perform an instruction multiple times. 
<br>
FORMAT : `while condition_is_true`

```matlab
% Example of a while loop
i = 1;

while i < 10
	disp(i)
	i = i + 1;
end

% this will print 1 up to 9

```

---
# References
<a name = "f1">1</a> : [Data Types](https://www.mathworks.com/help/matlab/data-types.html "More on Matlab Data Types")
 <br>
 <a name = "f2">2</a> : [Operators](https://www.mathworks.com/help/matlab/matlab_prog/matlab-operators-and-special-characters.html "More on Matlab Operators")
 <br>
  <a name = "f3">3</a> : [Comments](https://www.mathworks.com/help/matlab/matlab_prog/comments.html#:~:text=To%20add%20comments%20to%20MATLAB,up%20all%20the%20vector%20elements. "More on Matlab Comments")
 <br>
  <a name = "f4">4</a> : [Variables](https://www.mathworks.com/help/matlab/matlab_env/create-and-edit-variables.html "More on Matlab Variables")
 <br>
  <a name = "f5">5</a> : [Functions](https://www.mathworks.com/help/matlab/ref/function.html "More on Matlab Functions")
 <br>
  <a name = "f6">6</a> : [Conditional Statements](https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html "More on Matlab Conditional Statements")
 <br>
  <a name = "f7">7</a> : [For Loop](https://www.mathworks.com/help/matlab/ref/for.html "More on Matlab FOR Loops")
 <br>
   <a name = "f8">8</a> : [While Loop](https://www.mathworks.com/help/matlab/ref/while.html "More on Matlab WHILE Loops")
 <br>