Math [[Tips and Tricks]].

### Converting a Bit Count to a Byte Count
```
USING: bit-arrays.private
IN: scratchpad 138 bits>bytes .
18
```
I don't know why `bits>bytes` are in private. It's very useful! 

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
