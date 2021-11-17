# Under The Hood

## The `#lang` Line <sup>[1](#f1)</sup> 
Racket source files must always begin with a `#lang line`. (_pronounced as hash-lang_). This is used to determine the type of language to be used to interpret the source code, and there can only be 1 and only 1 `#lang` line in each source file. Dialects are typically notated with a `/` followed by the dialect language name. 
<br>

Under The Hood,  `#lang` works by discovering the reader* for the language, which is a Racket function. The source code is passed to the reader function and it returns a code describing a module. All the source code is then replaced with the new module, and evaluation continues from there. 

## Memory Allocation & Garbage Collection <sup>[2](#f2)</sup> 
Racket uses both `malloc` and allocation functions provided by a garbage collector. Racket CGC uses a conservative garbage collector. This collector is normally only recognizes pointers to the beginning of allocated objects. A pointer to the middle of a string will keep the string from being garbage collected.  However, there is an exception to this rule whereby the pointer is saved on the stack or registers may point to the middle of a collectable object. 

## Dr Racket <sup>[3](#f3)</sup> 
Racket comes with its own IDE, aka DrRacket. All source code files can be written and executed within this environment. DrRacket also supports multiple dialects of Racket, as well as some non-Racket languages. There are two ways to specify the language to use. The first is by selecting the `use the language decleared in the source` option (via `Language|Choose Language`) and specifying a specific language as part of the program usually by staring with the `#lang` line as mentioned above. 
<br>

Another option is to  select the `Language|Choose Language...` menu item, and choose a specific language. After changing the language, click `Run` to reset the language in the IDE. 

---
# References
<a name="f1">1</a>  : [The  `#lang` Line](https://beautifulracket.com/explainer/lang-line.html "More On Racket `#lang` line")
<br/>

<a name="f2">2</a>  : [Memory Allocation and Garbage Collection](https://docs.racket-lang.org/inside/im_memoryalloc.html "More On Racket Memory Allocation")
<br/>

<a name="f3">3</a>  : [DrRacket](https://docs.racket-lang.org/drracket/index.html "More On DrRacket")
<br/>
