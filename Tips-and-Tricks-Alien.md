Alien FFI [[Tips and Tricks]]:


### Iterating a byte array as a 32-bit array
Suppose you have a `byte-array` and you want to iterate it not byte for byte, but instead each 32 bit integer in it.

### Size of a struct in bytes
```factor
IN: scratchpad 0 0 50 50 <GpRect> class-of heap-size .
16
```

### Reading a cell from an arbitrary memory address
```factor
IN: scratchpad 0x1234 <alien> 0 alien-cell
Memory protection fault at address 1234

Type :help for debugging help.
``` 
Of course, the address 0x1234 is not readable so you get a memory protection fault in this case.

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

: (comparer) ( x y -- z )
    [ 0 alien-unsigned-4 ] bi@ key-side ;

: <comparer> ( -- alien )
    [ (comparer) ] comparer ;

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

Note that the given code is not completely safe. A fun experiment might be to replace the implementation of `(comparer)` with:
```factor
: (comparer) ( x y -- z )
    minor-gc [ 0 alien-unsigned-4 ] bi@ key-side ;
```
What happens and why?

### Writing assembler code

This example is based on the previous callback example. Instead of writing the element comparer function in Factor, we can use the built-in assembler to generate assembler code instead. Just for fun. Obviously it won't make any big performance difference in this scenario.

```factor
USING: alien alien.c-types alien.data alien.syntax
compiler.codegen.labels compiler.codegen.relocation
cpu.x86.64 cpu.x86.assembler cpu.x86.assembler.operands
kernel namespaces random sequences specialized-arrays ;
IN: examples.alien.callbacks

LIBRARY: libc

FUNCTION: void qsort ( void* base,
                       size_t num,
                       size_t width,
                       void* func ) ;

SPECIALIZED-ARRAY: uint

CALLBACK: int comparer ( void* arg1, void* arg2 ) ;

: assembly-compare ( uint1* uint2* -- -1/0/1 )
    init-relocation
    int { void* void* } cdecl [
        "gt" "lt" "end" [ define-label ] tri@
        ! Remember that these are 32 bit numbers.
        EBX param-reg-0 [] MOV
        ECX param-reg-1 [] MOV
        EBX ECX CMP
        "gt" get JG
        "lt" get JL
        RAX 0 MOV
        "end" get JMP
        "gt" resolve-label
        RAX 1 MOV
        "end" get JMP
        "lt" resolve-label
        RAX -1 MOV
        "end" resolve-label
    ]
    alien-assembly ;

: <comparer> ( -- alien )
    int { pointer: void pointer: void } cdecl [
        assembly-compare
    ]
    alien-callback ;

: random-array ( length -- seq )
    [ 100 random ] replicate ;

: qsort-seq ( seq type -- seq' )
    2dup >c-array [
        -rot [ length ] [ heap-size ] bi* <comparer> qsort
    ] keep ;

```