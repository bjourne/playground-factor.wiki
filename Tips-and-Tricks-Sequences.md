Sequence processing [[Tips and tricks]]:

### Splitting a sequence that might be too short
Say you want to split an arbitrary sequence so that new list is created with the 50 first elements and the remainder in the second list. Then you can write
```factor
IN: scratchpad 100 iota 50 cut
--- Data stack:
{ 0 1 2 3 4 5 6 7 8 9 10 11 12 13 ~36 more~ }
{ 50 51 52 53 54 55 56 57 58 59 60 61 62 63 ~36 more~ }
```
But if the sequence length is less than 50, then `cut` will throw an error. So then you use the `short` word:
```factor
IN: scratchpad 20 iota 50 short cut
{ 0 1 2 3 4 5 6 7 8 9 10 11 12 13 ~6 more~ }
{ }
```
You can also use the `short` word in combination with `cut*`.

### Testing If a Subsequence is Contained in a Sequence

Use the `subseq?` word for testing and `start` to get the start-index of the first subsequence in the sequence.
```factor
IN: scratchpad "birth" "it's your birthday" subseq? .
t
IN: scratchpad "birth" "it's your birthday" start
10
```

### Getting the Last N Elements of a Sequence Safely
Use `tail*` to get the last elements of a list:
```factor
IN: scratchpad 10 iota 3 tail* .
{ 7 8 9 }
```
If the sequence could be smaller than the number of elements to extract, use the `short` word:
```factor
IN: scratchpad 10 iota 50 short tail* .
{ 0 1 2 3 4 5 6 7 8 9 }
```

### Checking if all elements of a sequence are the same
```factor
IN: scratchpad { 1 2 3 } members length 1 <=
f
```
Better:
```factor
IN: scratchpad { 1 2 3 } all-equal?
f
```

### Pairing a sequence with itself shifted

Suppose you have a sequence and you want to pair each element in it with its predecessor. 

```factor
{ 4 9 8 -3 77 8 }
```
Should become
```factor
{ { 4 f } { 9 4 } { 8 9 } { -3 8 } { 77 -3 } { 8 77 } }
```
The first element is paired with `f` because it has no predecessor. [`sequences.shifted`](http://docs.factorcode.org/content/vocab-sequences.shifted.html) comes to the rescue!
```factor
IN: scratchpad { 4 9 8 -3 77 8 } dup 1 f <shifted> zip .
{ { 4 f } { 9 4 } { 8 9 } { -3 8 } { 77 -3 } { 8 77 } }
```
You can also pair the elements with their successors:
```factor
IN: scratchpad { 4 9 8 -3 77 8 } dup 1 f <shifted> zip .
{ { 4 9 } { 9 8 } { 8 -3 } { -3 77 } { 77 8 } { 8 f } }
```

### Checking if a string starts with a prefix
```factor
IN: scratchpad "-i=mooose" "-i=moo" head? .
t
```

### Zipping lists

It's easy when you only have two lists:
```factor
IN: scratchpad { 1 2 3 } { "a" "b" "c" } zip .
{ { 1 "a" } { 2 "b" } { 3 "c" } }
```
What if you have more than two? Use the flip word!

```factor
IN: scratchpad { { 1 2 3 4 } { "a" "b" "c" "d" } { 8 8 8 8 } } flip .
{ { 1 "a" 8 } { 2 "b" 8 } { 3 "c" 8 } { 4 "d" 8 } }
```

If the sequences lengths are unequal, the output is truncated to the shortest:
```factor
IN: scratchpad { 1 2 3 } { 4 } zip .
{ { 1 4 } }
```
Is there a zip with padding behavious?


### Uniquifying a list

```factor
IN: scratchpad { 5 9 8 5 } members .
{ 5 9 8 }
```

### Splitting a sequence at the given indices

```factor
: split-indices ( seq indices -- parts )
    over length suffix 0 prefix 2 clump [ first2 rot subseq ] with map ;
IN: scratchpad "Hello, how are you doing?" { 3 5 20 } split-indices .
{ "Hel" "lo" ", how are you d" "oing?" }
```
A use-case for an algorithm like this might be to split a large document. Say you want it in four chunks, where the first chunk should contain the first three pages, the second the next six ones, the third then following and the fourth all the remaining pages.


### Printing a tree
It's very common to want to print a tree with indentations showing its hierarchy:
```factor
USING: fry io kernel math prettyprint sequences strings ;
IN: examples.trees

GENERIC: node-children ( node -- nodes )

: node-print ( node indent -- )
    CHAR: \s <string> write short. ;

: tree-printer ( nodes indent -- )
    dup '[
        [ _ node-print ] [ node-children _ 2 + tree-printer ] bi
    ] each ;

M: object node-children drop f ;
M: sequence node-children ;

IN: scratchpad { 0 1 { 2 3 } { 7 { 8 } } } 0 tree-printer
0
1
{ 2 3 }
  2
  3
{ 7 ~array~ }
  7
  { 8 }
    8
```
The great thing here is that since `node-children` is generic, you can add your own methods to it to print any kind of tree you want. For example, the SSA tree Factor's compiler generates:
```factor
M: #recursive node-children child>> ;
M: #if node-children children>> ;

IN: scratchpad [ [ sq ] map ] build-tree 0 tree-printer
... omitted ...
```
Factor's open classes are very powerful!

### Printing a tree with walking factored out
Sometimes it might be necessary to factor out the traversal from the processing. Here is the last example with a node printing quotation given as a parameter instead of hard-coded:
```factor
SYMBOL: visited-nodes

: (tree-walker) ( quot: ( .. node depth -- ... ) depth node -- )
    dup visited-nodes get member? [ 3drop ] [
        dup visited-nodes [ swap suffix ] change
        [ rot swapd call( node depth -- ) ]
        [ [ 1 + ] dip node-children [ (tree-walker) ] with with each ] 3bi
    ] if ;

: tree-walker ( node quot: ( .. node depth -- ... ) -- )
    { } visited-nodes [ 0 rot (tree-walker) ] with-variable ;

: node-print ( node depth -- )
    2 * CHAR: \s <string> write short. ;

: tree-printer ( node -- )
    [ node-print ] tree-walker ;
```
This code also contains a "guard cache" so that the same node is not visited more than once. It's a useful feature when dealing with trees that can contain cycles.

### Filtering a tree
Continuing on from the previous example, one can also implement a polymorphic word for filtering a tree. 

```factor
GENERIC# set-node-children 1 ( node nodes -- node' )

: tree-filter ( nodes quot: ( ... elt -- ... ? ) -- nodes' )
    [ '[ dup node-children _ tree-filter set-node-children ] map ]
    [ filter ] bi ; inline recursive

M: object set-node-children ( node nodes -- node' )
    drop ;
M: sequence set-node-children ( node nodes -- node' )
    nip ;
```
`tree-filter` works on a tree just like `filter` does on a `sequence`:

```factor
IN: scratchpad { 1 { 2 3 4 { 2 0 0 } } 3 } [ 2 = not ] tree-filter .
{ 1 { 3 4 { 0 0 } } 3 }
```
Other interesting functions to implement could be `tree-map`, `tree-find` and `tree-length`.


### Limit the depth of the traversal


### Group a sequence with header and value rows mixed

This problem is common when you are processing html. Essentially, you have a sequence similar to:

```factor
{ "good numbers" 3 4 5 "bad numbers" 7 -1 
"boring numbers" "fun numbers" 128 64 "other" 0 } 
```

And the data structure you want to construct is an assoc:

```factor
{
    { "good numbers" { 3 4 5 } }
    { "bad numbers" { 7 -1 } }
    { "boring numbers" { } }
    { "fun numbers" { 128 64 } }
    { "other" { 0 } }
}
```
How do you do it? One way is with reduce:

```factor
{ } [ 
    dup string? 
    [ { } 2array suffix ] 
    [ [ unclip-last first2 ] dip suffix 2array suffix ] if 
] reduce
```

Another way is using `each` and mutation operations.
```factor
f "key" [ 
    H{ } [ 
        '[ dup string? [ "key" set ] [ "key" get _ push-at ] if  ] each 
    ] keep 
] with-variable
```

### Grouping a Sequence
Say you want to reshape a list of 100 numbers into a 10x10 matrix. It's easy using the `group` word:

```factor
: random-matrix ( -- matrix )
    100 [ 100 random ] replicate 10 group ;
```

Another use for `group` is when you have a big assoc literal that is unwieldy to type out, like so:

```factor
{ { "firstname" "Olle" } { "lastname" "Knutsson" } { "shoesize" 47 } 
{ "preferred-fruit" "pineapple" } { avg-score 1.309 } ... }
```
And so on. It gets fairly syntax-heavy. A clearer way is this:

```factor
{ "firstname" "Olle" "lastname" "Knutsson" "shoesize" 47 
"preferred-fruit" "pineapple" "avg-score" 1.309 ... } 2 group
```


### Apply a Quotation to Each Cell in a Table
Applying a quotation to each element of a sequence is done easily using the `map` word. But what about a table or matrix? This is one way, assuming we have the `random-matrix` word defined previously:

```factor
IN: scratchpad random-matrix [ [ sq ] map ] map .
{
    ...
}
```
But a better way is to use the aptly named `matrix-map` word for the same effect:
```factor
IN: scratchpad random-matrix [ sq ] matrix-map .
{
    ...
}
```

### Swapping the contents of two vectors
Best way I've found is this, which is not so good:

```factor
IN: V{ 9 9 9 } V{ 7 7 7 } [ [ dup >array ] bi@ spin [ 0 rot copy ] 2bi@ ] 2keep
```

### Calculating Cumulative Results

The `cum-map` word is defined in `math.statistics` but it has many interesting uses in non-mathematical contexts too. Often a complicated reduce can be refactored into a beautiful use of `cum-map`. Say you have a salary of 15 €/h and you have been promised some specific yearly salary increases. To find out what your future salaries will be:

```factor
IN: { 0.06 0.04 0.09 0.02 0.12 } 15 [ 1 + * ] cum-map
{ 15.9 16.536 18.02424 18.3847248 20.59089177600001 }
```
The number in the sequence represents increases in percentages. So the first year you gain 6% the second year 4% and so on.

Another example, say you want to create the directory structure `foo/bar/baz/boo` and all directories in between. `cum-map` again!

```factor
IN: "foo/bar/baz/boo" "/" split { } [ suffix ] cum-map [ "/" join make-directory ] each
```
The `make-directories` word is better to use here but you get the point.

### Building Your Own Map

`map` is a high-level word in Factor. Here is how you can "go under the hood" and construct your own variant. In this example each element of an integer array is squared.

```factor
: square-array ( arr len i -- )
    2dup = [ 3drop ] [
        ! arr len i
        swapd 2dup 2dup
        ! len arr i arr i arr i
        slot dup fixnum*
        ! len arr i arr i elt^2
        -rot
        ! len arr i elt arr i
        set-slot
        ! len arr i
        swapd 1 fixnum+
        ! arr len i+1
        square-array
    ] if ;

IN: scratchpad 100 7 <array> dup dup length 2 + 2 square-array
--- Data stack:
{ 49 49 49 49 49 49 49 49 49 49 49 49 49 49 ~86 more~ }
```
The obscene amount of stack shuffling is because the word only uses Factor primitives. Also note that the index run from 2 to 102 because the zeroth and first slot of an array is reserved.


### Generating elements until an error is thrown
This is a variant of the [`produce`](http://docs.factorcode.org/content/word-produce,sequences.html) pattern:

```factor
: produce-until-error ( quot -- error seq )
    '[ [ @ t ] [ f ] recover ] [ ] produce ; inline

IN: scratchpad [ 10 random 10 random / ] produce-until-error

--- Data stack:
T{ division-by-zero f 0 }
{ 1+3/4 6 3 3/4 3+1/2 0 8 3/7 1/7 }
```