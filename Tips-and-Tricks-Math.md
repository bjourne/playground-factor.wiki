Math [[Tips and Tricks]].

### Converting a Bit Count to a Byte Count
```
USING: bit-arrays.private
IN: scratchpad 138 bits>bytes .
18
```
I don't know why `bits>bytes` are in private. It's very useful! 

### Fast dot product calculation

Here is the usual way to calculate the dot product between two vectors:

```factor
USING: math.vectors ;
IN: scratchpad { 3 4 5 6 } { 10 0 0 20 } v. .
150
```

You can also use the [double-4](http://docs.factorcode.org/content/word-double-4,math.vectors.simd.cords.html) vector type for performance intensive calculations:

```factor
USING: math.vectors math.vectors.simd.cords ;
IN: scratchpad double-4{ 3 4 5 6 } double-4{ 10 0 0 20 } v. .
150.0
```

This is faster because SIMD instructions can now be employed. You can see what kind of code is emitted using:

```factor
IN: scratchpad [ { double-4 double-4 } declare v. ] disassemble
...
00007f3380305e4c: 488b4909        mov rcx, [rcx+0x9]
00007f3380305e50: 480f284007      movaps xmm0, [rax+0x7]
00007f3380305e55: 490f284c2407    movaps xmm1, [r12+0x7]
00007f3380305e5b: 660f59c1        mulpd xmm0, xmm1
00007f3380305e5f: 0f28c8          movaps xmm1, xmm0
00007f3380305e62: 660f7cc8        haddpd xmm1, xmm0
00007f3380305e66: 480f284307      movaps xmm0, [rbx+0x7]
00007f3380305e6b: 480f285107      movaps xmm2, [rcx+0x7]
00007f3380305e70: 660f59c2        mulpd xmm0, xmm2
00007f3380305e74: 0f28d0          movaps xmm2, xmm0
00007f3380305e77: 660f7cd0        haddpd xmm2, xmm0
00007f3380305e7b: f20f58ca        addsd xmm1, xmm2
00007f3380305e7f: 4983ee08        sub r14, 0x8
...
```

### Unpacking a Bitfield

```factor
USING: arrays fry kernel math math.bitwise sequences sorting ;
IN: examples.math.bits

: find-above ( bitspec bitofs -- bitofs' )
    [ natural-sort ] [ '[ _ > ] ] bi* find nip ;

: bit-positions ( bitspec -- seq )
    dup dup [ find-above 64 or ] with map
    [ dupd [ swap - ] [ drop f ] if* 2array ] 2map ;

: extract-bits ( x bitofs bitcount -- value )
    -rot neg shift swap bits ;

: unpack-bitfield ( 64bit bitspec -- values )
    bit-positions [ first2 extract-bits ] with map ;
```

Usage:

```factor
IN: scratchpad 0b11111111 { 0 3 5 } unpack-bitfield .
{ 7 3 7 }
```
