# Data Structures and Libraries

## Queues <sup>[#](#f#)</sup>
A queue is nothing but a FIFO data structure. 

```Racket
(queue 1 2 3 4 5) ;this queue has a head of 1 and tail of 5


;Adding items to a queue
(enqueue 6 (queue 1 2 3 4 5)) ;this adds 6 at the end, and updates the tail to 6
```

### Banker's Queue

A Banker's queue is a amortized queue obtained using Banker's method. It provides a amortized running time of O(1) for `head`, `tail` and `enqueue` operations. 

### Implicit Queue
This type of queue is obtained by applying the technique called _Implicit Recursive Slowdown_. It also has a amortized running time of O(1) for the operations `head`, `tail` and `enqueue` operations. 

## Random Access List <sup>[#](#f#)</sup>
Random Access List are list data structures that provides array-like lookup and update operations. 

```Racket
;Example of creating a list

(list 1 2 3 4 5)

(cons 4 (list 1 2 3 4 5)) ;returns (4 1 2 3 4 5)
(cons (list 1 2 3) 4) ;returns ((1 2 3) . 4)
```

### Binary Random Access List
Binary Random Access List are Random Access List implemented as a framework of binary numerical representations using complete binary leaf trees. 

### Skew Binary Random Access List
Similar to Binary Random Access List and has all the list operations. It provides a worst case running time of O(1) for the operations `cons`, `first` and `rest` and O(log(n)) for the operations `list-ref` and `list-set`. 

## Red Black Trees <sup>[#](#f#)</sup>

Red Black Trees are a type binary tree in which every node is colored either red or black. It follows 2 balance invariants : <br>
* No red node has a red child
* Every payh from root to an empty node has the same number of black nodes
```Racket
;Example of creating a red-black tree

(redblacktree < 1 2 3 4 5)
;This tree has 2 as the root node and < as the comparison function
```

---
# References
<a name="f#">#</a>  : [Queues](https://docs.racket-lang.org/functional-data-structures/Queues.html "More On Racket Queues")
<br/>

<a name="f#">#</a>  : [Random Access List](https://docs.racket-lang.org/functional-data-structures/Random_Access_Lists.html "Racket Random Access List")
<br/>

<a name="f#">#</a>  : [Red Black Trees](https://docs.racket-lang.org/functional-data-structures/Red-Black_Trees.html "More On Racket Red Black Trees")
<br/>

