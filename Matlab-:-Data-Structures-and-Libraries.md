## Libraries 
Matlab Libraries are called toolboxes, which are a collections of utility functions.

### Curve Fitting Toolbox <sup>[#](#f#)</sup>
Provides an app and functions for fitting curves and surfaces to data. This toolbox allows the users to perform exploratory data analysis, preprocess and post-process data, cmpare candidate models, and remove outliers. 

## Data Structures
### Structures <sup>[#](#f#)</sup>
An array with named fields that can contain data of varying types and sizes. 
<br>
FORMAT : `variable_name = struct`
```matlab
% Example of creating and using a struct

struct_array = struct;

% filling up the struct with fields
for i=1:10
	% will create a field with the name `field_name_1` in the struct
	struct_array(i).field_name_1 = value_1; 
	struct_array(i).field_name_2 = value_2;
end

% This for loop below will print all the data stored in the struct
for i=1:10
	disp(struct_array(i).field_name_1)
	disp(struct_array(i).field_name_2)
end
```

### Arrays <sup>[#](#f#)</sup>
A collection of data in the form of a list where each individual element can be accessed by the index. In matlab, all arrays are in the form of a matrix.
<br>
FORMAT : `array_name = (size);`
```matlab
% Example of creating a 1x5 matrix

array = (5); % creates an array with 5 slots

% fills the array with numbers
for i=1:5
	array(i) = i;
end

% creating a 3x2 matrix
matrix = [1 2 3; 4 5 6] 

% representation of how it looks like in memory
% [	1 2 3
%	4 5 6	]
```

### Tables <sup>[#](#f#)</sup>
A data type for column-oriented or tabular data that is usually stored as columns in a text file or spreadsheets.
<br>
FORMAT : `table_name = table(field_names)`
```matlab
% Exaple of creating a table

name = ['A'; 'B']
age = [10; 20]

% created the table and uses the variable names as the table header
T = table(name, age) 

%{
produced results 
	name	age
	"A"		10
	"B"		20
%}
```
### Cells <sup>[#](#f#)</sup>
A data type with indexed data containers. Each cell can contain any type of data.
<br>
FORMAT : `cell_name = {data_to_store}`
```matlab
% Example of creating a cell

% c = cell instance
c = { 42, "X"}

disp(c{1}) % This will print 42
disp(c(1)) % This will print {[42]}
```
---
# References
<a name = "f#">#</a> : [Curve Fitting Toolbox](https://www.mathworks.com/products/curvefitting.html "More on Matlab Curve Fitting Toolbox")
 <br>
 <a name = "f#">#</a> : [Structures](https://www.mathworks.com/help/matlab/ref/struct.html "More on Matlab Structure")
 <br>
<a name = "f#">#</a> : [Arrays](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html "More on Matlab Arrays and Matrices")
 <br>
 <a name = "f#">#</a> : [Table](https://www.mathworks.com/help/matlab/tables.html "More on Matlab Table")
 <br>
 <a name = "f#">#</a> : [Cells](https://www.mathworks.com/help/matlab/cell-arrays.html "More on Matlab Cells")
 <br>