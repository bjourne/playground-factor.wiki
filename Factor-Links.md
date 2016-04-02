Read and watch these to learn more about Factor.

* [Factor: an extensible interactive language](https://www.youtube.com/watch?v=f_0QlhYlS8g)
* [Why Concatenative Programming Matters](http://evincarofautumn.blogspot.se/2012/02/why-concatenative-programming-matters.html)
* [The Theory of Concatenative Combinators](http://tunes.org/~iepos/joy.html)

### Compiler
* Alex Vondrak
 * [Global Value Numbering in Factor](https://github.com/ajvondrak/thesis/blob/master/thesis.pdf)
* Dan Ehrenberg
 * [Useless Factor: Instruction scheduling for register pressure](http://useless-factor.blogspot.se/2010/02/instruction-scheduling-for-register.html)
* Slava Pestov
 * [New low-level optimizer and code generator](http://factor-language.blogspot.se/2008/11/new-low-level-optimizer-and-code.html)
 * [Factor: Instruction scheduling for register pressure](http://www.reddit.com/r/programming/comments/b0tl0/factor_instruction_scheduling_for_register/)
 * [Global float unboxing and some other optimizations](http://factor-language.blogspot.se/2009/08/global-float-unboxing-and-some-other.html)

### General
* Daniel Ehrenberg
 * [Pattern matching in concatenative programming
languages](http://micsymposium.org/mics_2009_proceedings/mics2009_submission_72.pdf)

### Syntax

* Slava Pestov
 * [Unboxed tuple arrays in Factor](http://factor-language.blogspot.se/2009/05/unboxed-tuple-arrays-in-factor.html)


### Virtual Machine

* Dan Ehrenberg
 * [Useless Factor: A quick intro to garbage collection](http://useless-factor.blogspot.se/2008/02/quick-intro-to-garbage-collection.html)
* Slava Pestov
 * [Mark-compact garbage collection for oldest generation, and other improvements](http://factor-language.blogspot.se/2009/11/mark-compact-garbage-collection-for.html)
 * [Replacing GNU assembler with Factor code](http://factor-language.blogspot.se/2010/01/replacing-gnu-assembler-with-factor.html)

## Other Useful Links

Not directly about Factor, but good to read if you want to understand how Factor works internally.

### Garbage Collection

* Pekka Enberg
 * [Garbage Collection and JIT](http://penberg.blogspot.se/2009/07/garbage-collection-and-jit.html)
* Amer Diwan, Eliot Moss, Richard Hudson
 * [Compiler Support for Garbage Collection in a Statically Typed Language](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.56.1641)
* Hacker News
 * [The Bartlett mostly copying collector is just a really neat design](https://news.ycombinator.com/item?id=7741167) (precise gc is probably better)

### Inline Caches

* Mads Sig Ager
 * [High Performance JavaScript Engine](https://www.youtube.com/watch?v=FrufJFBSoQY) (~19:40-28:00)

### Register Allocation
* Jakob Stoklund Olesen 
 * [Greedy Register Allocation in LLVM 3.0](http://blog.llvm.org/2011/09/greedy-register-allocation-in-llvm-30.html)
* Massimiliano Poletto, Vivek Sarkar
 * [Linear Scan Register Allocation (1999)](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.27.2462)