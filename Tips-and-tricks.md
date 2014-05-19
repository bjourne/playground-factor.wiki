Some common Factor patterns that are good to know.

[Sequence Processing Tips and Tricks](Sequence Processing Tips and Tricks)

## Tricks and Non-obvious Patterns
### Fallback for Missing Value
Suppose you have a value that may be false. Such as a string which represents the username or is false if no user has logged in. Then you can coerce the value to a string like this:

```factor
: ensure-username ( username/f -- username' )
    "Unknown user" or ;
```

This is similar to how `COALESCE` works in SQL, or the null-coalescing operator `??` works in C#:

```sql
select coalesce(username, 'Unknown user')
```
```c#
var u = username ?? "Unknown user"
```
Note that in Factor, unlike some other languages, an empty sequence or string is considered to be true. So to replace an empty string or sequence with a default value you would instead write:
```factor
: ensure-name ( name -- name' )
    [ "Unknown user" ] when-empty ;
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

## Common Algorithms
### Generate Candidates Until One Satisfies a Criteria
This situation often comes up when you want to get something random, but with a condition. The basic idea is to generate candidates and cull those until we find something suitable. Say we want to generate a random prime < 1000:

```factor
USE: math.primes
IN: [ 1000 random dup prime? ] [ drop ] until .
983
```

Although this is my preferred solution you could also solve the problem using the `lists.lazy` vocab. Then we can create an infinite list of numbers, filter out those that are prime and taking the first one of them:

```factor
IN: USE: lists lists.lazy
IN: 1 [ drop 1000 random ] lfrom-by [ prime? ] lfilter car .
661
```

### Cloning a Nested Data Structure
The `clone` word only operates on the instance given to it so it is not enough if you want to perform a deep copy of a large object. But it is easy to write a word that recursively clones all parts of a nested tuple:

```factor
: deepclone ( tuple -- tuple' )
    tuple>array [ dup tuple? [ deepclone ] [ clone ] if ] map >tuple ;
```
That's not good enough. It needs to be extended to work with other mutable types like vectors and hash tables.

## CSV
### Save a Two Dimensional Data Structure as a CSV

This is incredibly easy using the csv vocab. Perhaps you have a list of celebrities with birth dates that you want to save:

```factor
IN: { { "Roger Moore" 1927 } { "Tom Cruise" 1962 } { "Marilyn Monroe" 1926 } } 
IN: [ present ] matrix-map csv>string .
"Roger Moore,1927\nTom Cruise,1962\nMarilyn Monroe,1926\n"
IN: { { "Roger Moore" 1927 } { "Tom Cruise" 1962 } { "Marilyn Monroe" 1926 } } 
IN: [ present ] matrix-map "celebs.csv" utf8 csv>file
```
The csv vocab expects all cells to be strings so we use the `present` word to stringify the possibly non-stringy cells. You should absolutely prefer to use the csv vocab rather than the seemingly equivalent `[ "," join ] map "\n" join` code because the former handles escaping and other weird special cases.


## Filesystem

### Show the File Size(s) of a File
This code shows two values, the file size in bytes and how many bytes it occupies on disk:
```factor
IN: USE: io.files.info
IN: "resource:basis/io/files/info/info.factor" file-info [ size>> ] [ size-on-disk>> ] bi
```

### Find Files in a Directory Tree
Say you want to find all .factor-files in a tree:
```factor
IN: USE: io.directories.hierarchy
IN: "." directory-tree-files [ ".factor" tail? ] filter
```
Here is a little more involved example; listing all .factor-files in a directory tree, filter out those larger than 30kb in size and showing the result in a nice table:

```factor
: ensure-username ( username/f -- username' )
    "Unknown user" or ;
```

```factor
USING: io.directories.hierarchy io.files.info ;

: big-factor-files ( tree -- )
    dup directory-tree-files [ 
        append-path dup file-info size>> 2array 
    ] with map 
    [ first2 [ ".factor" tail? ] [ 30000 > ] bi* and ] filter 
    [ second neg ] sort-with simple-table. ;
```

### Tailing a file
Running `tail -f /var/log/logfile.1` is common for system administration tasks. Here is how you create a tail utility in Factor:

```factor
USING: accessors io io.encodings.utf8 io.files io.monitors kernel namespaces ;
IN: examples.files.tail

: emit-changes ( monitor -- )
    dup next-change drop
    input-stream get output-stream get stream-copy* flush
    emit-changes ;

: seek-input-end ( -- )
    0 seek-end input-stream get stream>> stream-seek ;

: tail-file ( fname -- )
    [
        dup f <monitor> swap utf8 [
            seek-input-end emit-changes
        ] with-file-reader
    ] with-monitors ;
```

It will probably only work on Unixes and not Windows.

## Calendar

### Generating Time Series
Generate all dates since January 1st of the current year:

```factor
IN: today 1 >>month 1 >>day 
[ dup today <=> +lt+ = ] [ [ 1 days time+ ] keep ] produce nip 
```

## Math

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

## Process management

### Running a process and collecting its output
Say you want to get a diff from a git respository:

```factor
IN: "/path/to/git-repo" [ "git diff" utf8 [ lines ] with-process-reader ] with-directory
```

## String handling

### Split a String on Whitespace
This is an incredibly common task that might not be obvious how to do in Factor. Python has a handy `split()` method on strings that you can use:

```python
u"foo    \u00a0bar\u205Fmeh".split()
[u'foo', u'bar', u'meh']
```

Factor has a `split` word found in `splitting` that seem similar. However it requires you to specify what delimiters to split on so you might use it like this:

```factor
IN: "foo    \u0000a0bar\u00205Fmeh" " \n\t" split harvest .
{ "foo" " bar meh" }
```
But to make it work properly you need to list all possible whitespace characters to split on which is a tedious job since there are so many of them in the unicode standard. It is better to use `blank?` from `unicode.categories`:

```factor
IN: "foo    \u0000a0bar\u00205Fmeh" [ blank? ] split-when harvest .
{ "foo" "bar" "meh" }
```

Factor doesn't have default function arguments which is why it is longer than the Python equivalent. You might also use the `split` word from the `pcre` vocab which offers a succinct alternative:

```factor
IN: QUALIFIED: pcre
IN: "foo    \u0000a0bar\u00205Fmeh" "\\s" pcre:split .
{ "foo" "bar" "meh" }
```

## Sequence processing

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


## Threads

### Using Timeouts

You may wish to do something for a certain amount of time or limit the amount of time you're waiting for something. The `with-timeout*` combinator in `io.timeouts` let you express that in a very decoupled way:
```factor
TUPLE: timed-obj a b cancelled ;

M: timed-obj cancel-operation
    t >>cancelled drop "operation cancelled" print flush ;

: do-action ( obj -- )
    "doing stuff" print flush yield
    dup cancelled>> [ drop ] [ do-action ] if ;

IN: scratchpad "a" "b" f timed-obj boa 1 seconds [ do-action ] with-timeout*
doing stuff
...
doing stuff
operation cancelled
IN: scratchpad
```



### Greeter Threads
This is how you run 10 cooperative threads in parallel:

```factor
: greeting ( n -- )
    self id>> "greeting %d from %d...\n" printf flush ;
: delay ( -- )
    1 seconds sleep ;
: greeter ( -- )
    10 iota [ greeting delay ] each ;

IN: 10 [ [ greeter ] "printer" spawn drop ] times 20 seconds sleep 
```
If you are using Windows, you might try this little experiment. Replace the `delay` word with:
```factor
: delay ( -- )
    1000 0 SleepEx drop ;
```
Note how the program now behaves differently. The reason is cooperative multitasking which is much more limited than preemptive one.

## Socket Programming
Factor of course has high-level words for working with the Internet. But it also exposes the operating systems raw socket api, untouched. 

### A Simple HTTP Client Using the Low-level Socket API

Note the use of the `EXCLUDE:` word. `send` is defined both in `io.sockets` and `windows.winsock` or `unix.ffi`.

```factor
USING: byte-arrays io.sockets.private kernel sequences system vocabs.parser ;
EXCLUDE: io.sockets => send ;
IN: socket-examples

<< os windows? [ "windows.winsock" ] [ "unix.ffi" ] if use-vocab >>

: do-http ( host -- arr )
    ! Step 1. Resolve the host.
    80 <inet> resolve-host first
    ! Step 2. Create a socket.
    AF_INET SOCK_STREAM IPPROTO_TCP socket
    ! Step 3. Connect to the host.
    [
        swap make-sockaddr/size connect 0 assert=
    ]
    ! Step 4. Send a GET request
    [
        "GET / HTTP/1.1\r\n\r\n" dup length [ 0 send ] keep assert=
    ]
    ! Step 5. Recv data into a byte buffer.
    [
        100 dup <byte-array> swap [ 0 recv ] 2keep swapd assert=
    ] tri ;
```

### Resolving Host Names
There are two functions in the socket api:s which you can use for hostname resolving; `getaddrinfo` and `gethostbyname`. The latter has several disadvantages and should not be used in production code. But never-the-less here is how you use it:

```factor
: resolve-v2 ( host -- stuff )
    gethostbyname addr-list>> void* deref 0 alien-unsigned-4 inet_ntoa ;
IN: scratchpad "www.factorcode.org" resolve-v1
"166.78.160.216"
```

Here is how `getaddrinfo` is used. 

```factor
DESTRUCTOR: freeaddrinfo

: addrinfo-hints ( -- hints )
    addrinfo <struct>
        IPPROTO_TCP >>protocol
        AF_UNSPEC >>family
        SOCK_STREAM >>socktype ;

: resolve-v1 ( host -- stuff )
    ! host plus three more arguments to getaddrinfo. Note that the
    ! last argument is an output argument to be filled in by the
    ! function.
    f addrinfo-hints { void* } [
        ! Run getaddrinfo and attach a destructor to the allocated
        ! addrinfo.
        [ getaddrinfo 0 assert= ] with-out-parameters &freeaddrinfo
        ! "Cast" it to an addrinfo and follow the path. Kind of like
        ! ptr->ai_addr->sin_addr in C.
        addrinfo memory>struct addr>> sockaddr-in memory>struct addr>>
        inet_ntoa
    ] with-destructors ;
IN: scratchpad "www.factorcode.org" resolve-v1 .
"166.78.160.216"
```
## UI

### Text File Viewer
```factor
USING: accessors fry io.encodings.utf8 io.files kernel ui ui.gadgets.editors
ui.gadgets.scrollers ;
IN: examples.ui.editor

: show-file ( file -- )
    <multiline-editor> { 300 400 } >>pref-dim
    over utf8 file-contents over set-editor-string <scroller>
    swap '[ _ _ open-window ] with-ui ;

IN: scratchpad "/tmp/path.txt" show-file
```

### Tailing a File Into an Editor
This example builds on a previous one and demonstrates how to get `tail -f` output of a file into an editor gadget.
```factor
USING: accessors continuations documents formatting fry io io.encodings.utf8
io. io.monitors io.streams.string kernel sequences strings threads ui
ui.gadgets.editors ui.gadgets.scrollers ;
IN: examples.ui.tail-editor

: safe-next-change ( monitor -- change/f )
    [ next-change ] [ 2drop f ] recover ;

: read-all ( stream -- str )
    <string-writer> [ stream-copy* ] keep >string ;

: doc-append ( doc string -- )
    over doc-string prepend swap set-doc-string ;

: monitor-to-doc ( doc stream monitor -- )
    3dup safe-next-change [
        read-all doc-append monitor-to-doc
    ] [ 3drop 2drop ] if ;

: connect-monitor-to-doc ( doc monitor -- )
    [ path>> utf8 <file-reader> ] keep
    '[ _ _ _ monitor-to-doc ] "Tailer" spawn drop ;

: run-gui ( monitor -- )
    <multiline-editor> { 400 500 } >>pref-dim [
        model>> swap connect-monitor-to-doc
    ] [
        <scroller> swap path>> "Tailing '%u'" sprintf
    ] 2bi '[ _ _ open-window ] with-ui ;

: tail-file-in-window ( fname -- )
    [ f [ run-gui ] with-monitor ] with-monitors ;

IN: scratchpad "/path/to/log.1" tail-file-in-window
```

## Introspection

### See the Generated Assembler Code
Suppose you create a function, `hyp`, and want to see what assembler code Factor generates for it: 

```factor
IN: scratchpad : hyp ( x y -- z ) [ sq ] bi@ + sqrt ;
IN: scratchpad \ hyp disassemble
00007f46fba0e660: 89059a39ecfe    mov [rip-0x113c666], eax
00007f46fba0e666: 4883ec08        sub rsp, 0x8
00007f46fba0e66a: 4983c708        add r15, 0x8
00007f46fba0e66e: 498b0e          mov rcx, [r14]
00007f46fba0e671: 498b5ef8        mov rbx, [r14-0x8]
00007f46fba0e675: 49891e          mov [r14], rbx
00007f46fba0e678: 49890f          mov [r15], rcx
00007f46fba0e67b: e820bb31ff      call 0x7f46fad2a1a0 (*)
00007f46fba0e680: 4983ef08        sub r15, 0x8
00007f46fba0e684: 4983c610        add r14, 0x10
00007f46fba0e688: 498b4f08        mov rcx, [r15+0x8]
00007f46fba0e68c: 49890e          mov [r14], rcx
00007f46fba0e68f: 49894ef8        mov [r14-0x8], rcx
00007f46fba0e693: e808bb31ff      call 0x7f46fad2a1a0 (*)
00007f46fba0e698: e8a3462aff      call 0x7f46facb2d40 (+)
00007f46fba0e69d: 89055d39ecfe    mov [rip-0x113c6a3], eax
00007f46fba0e6a3: 4883c408        add rsp, 0x8
00007f46fba0e6a7: 488d1d05000000  lea rbx, [rip+0x5]
00007f46fba0e6ae: e91dd308ff      jmp 0x7f46faa9b9d0 ([ \ sqrt ~array~ 0 ~array~ inline-cache-miss-tail ])
00007f46fba0e6b3: 0000            add [rax], al
00007f46fba0e6b5: 0000            add [rax], al
00007f46fba0e6b7: 0000            add [rax], al
00007f46fba0e6b9: 0000            add [rax], al
00007f46fba0e6bb: 0000            add [rax], al
00007f46fba0e6bd: 0000            add [rax], al
00007f46fba0e6bf: 00              invalid
```
Compared to what assembler is generated with the optimizing compiler turned off:
```factor
IN: scratchpad disable-optimizer
IN: scratchpad : hyp ( x y -- z ) [ sq ] bi@ + sqrt ;
IN: scratchpad disassemble
00007f46fba0d8b0: 89054a47ecfe          mov [rip-0x113b8b6], eax
00007f46fba0d8b6: 4883ec18              sub rsp, 0x18
00007f46fba0d8ba: 48b8944b670b477f0000  mov rax, 0x7f470b674b94
00007f46fba0d8c4: 4983c608              add r14, 0x8
00007f46fba0d8c8: 498906                mov [r14], rax
00007f46fba0d8cb: e8105428ff            call 0x7f46fac92ce0 (bi@)
00007f46fba0d8d0: e86b542aff            call 0x7f46facb2d40 (+)
00007f46fba0d8d5: 89052547ecfe          mov [rip-0x113b8db], eax
00007f46fba0d8db: 4883c418              add rsp, 0x18
00007f46fba0d8df: 488d1d05000000        lea rbx, [rip+0x5]
00007f46fba0d8e6: e9e5e008ff            jmp 0x7f46faa9b9d0 ([ \ sqrt ~array~ 0 ~array~ inline-cache-miss-tail ])
00007f46fba0d8eb: 0000                  add [rax], al
00007f46fba0d8ed: 0000                  add [rax], al
00007f46fba0d8ef: 00                    invalid
```

### See the Call Flow Graph
Factor even lets you access the cfg it generates for a word. Here it is using the `hyp` word defined in the previous section:
```factor
USE: compiler.cfg.debugger compiler.cfg.graphviz ;
IN: scratchpad \ hyp test-regs first cfgviz "/tmp/hyp" "png" "dot" graphviz
```
The graph will be rendered to `/tmp/hyp.png`. You need to have Graphviz installed.