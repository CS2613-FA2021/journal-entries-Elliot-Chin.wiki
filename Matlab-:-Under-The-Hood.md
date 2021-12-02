# Under The Hood
## Matlab
Matlab is a interpreted language <sup>[#](#f#)</sup>. In most cases, there is no intermediate form. An encrypted intermediate form of Matlab called `pcode` <sup>[#](#f#)</sup> exist which main function is to encrypt code rather than compile it (even though there is some partial compilation involved) but it still requires the Matlab environment to be installed. 

## Memory Allocation <sup>[#](#f#)</sup>
### Arrays 
When a numeric or character array is assigned to a variable, Matlab allocates a contiguous block of memory and stores the array data in that block. It also stores the information about the array data such as its class and dimensions in a seperate block of memory called the *header*. 

### Structure and Cell Arrays
Structure and cell arrays are stored in a noncontiguous block in memory. A header is created for the array and for each field of the structure or for each cell in the cell array. The space required for these data types depends on the data it holds and how it was constructed. 

## Garbage Collection (GC) <sup>[#](#f#)</sup>
Generated C++ code provides GC via the object destructors and the Matlab runtime's internal memory manager optimizes to avoid heap fragmentation. Preallocating arrays in Matlab will reduce the number of calls to the memory manager and heap fragments. 

---
# References
 <a name = "f#">#</a> : [Interpreted Languages](https://www.geeksforgeeks.org/difference-between-compiled-and-interpreted-language/#:~:text=An%20interpreted%20language%20is%20a,executed%20by%20some%20other%20program. "More on Interpreted Language")
 <br>
  <a name = "f#">#</a> : [Pcode](https://www.yourdictionary.com/p-code "More on Pcode")
 <br>
 <a name = "f#">#</a> : [Memory Allocation](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html "More on Matlab memory allocation")
 <br>
  <a name = "f#">#</a> : [Garbage Collection](https://www.mathworks.com/help/compiler_sdk/cxx/about-memory-management-and-cleanup.html "More on Matlab Garbage Collection")
 <br>