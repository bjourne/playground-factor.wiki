Alien FFI [[Tips and Tricks]]:

### Using alien callbacks

The alien FFI is very intuitive, but figuring out how callbacks are supposed to work can be tricky. The below code demonstrates how one can call the libc function `qsort` which expects a callback comparator parameter:

```factor
USING: alien alien.accessors alien.c-types alien.data
alien.syntax kernel math math.functions random sequences
specialized-arrays trees.private ;
IN: examples.alien.callbacks

LIBRARY: libc

FUNCTION: void qsort ( void* base,
                       size_t num,
                       size_t width,
                       void* func ) ;

SPECIALIZED-ARRAY: uint

CALLBACK: int comparer ( void* arg1, void* arg2 ) ;

: <comparer> ( -- alien )
    [
        [ 0 alien-unsigned-4 ] bi@ key-side
    ] comparer ;

: random-array ( length -- seq )
    [ 100 random ] replicate ;

: qsort-seq ( seq type -- seq' )
    2dup >c-array [
        -rot [ length ] [ heap-size ] bi* <comparer> qsort
    ] keep ;
```
Called like this:
```factor
IN: scratchpad 10 random-array uint qsort-seq
uint-array{ 6 22 24 46 63 65 74 76 83 90 }
```

Obviously, using Factor's native sorting features are much better.


### Writing assembler code

This example is based on the previous callback example. Instead of writing the element comparer function in Factor, we can use the built-in assembler to generate assembler code instead. Just for fun. Obviously it won't make any big performance difference in this scenario.