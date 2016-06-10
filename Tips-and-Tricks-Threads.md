Threading and concurrency [[Tips and Tricks]].

### Killing a Thread

When you just want to shoot it down in cold blood.

### Inspecting a Threads Dynamic Variables

Each thread has its own dynamic variables. You can trivially verify it by running the following code:


... I guess I'm wrong, they don't get their own dynamic scope.

### Using Timeouts

You may wish to do something for a certain amount of time or limit the amount of time you're waiting for something. The `with-timeout*` combinator in `io.timeouts` let you express that in a very decoupled way:
```factor
TUPLE: timed-obj a b cancelled ;

M: timed-obj cancel-operation
    t >>cancelled drop "operation cancelled" print flush ;

: do-action ( obj -- )
    "doing stuff" print flush yield
    dup cancelled>> [ drop ] [ do-action ] if ;

IN: scratchpad "a" "b" f timed-obj boa 1 seconds 
[ do-action ] with-timeout*
doing stuff
...
doing stuff
operation cancelled
IN: scratchpad
```

### Greeter Threads
This is how you run 10 cooperative threads in parallel:

```factor
USING: accessors calendar formatting io kernel math sequences threads ;
IN: examples.threads.greeters

: greeting ( n -- )
    self id>> "greeting %d from %d...\n" printf flush ;
: delay ( -- )
    1 seconds sleep ;
: greeter ( -- )
    10 iota [ greeting delay ] each ;

: main ( -- )
    10 [ [ greeter ] "printer" spawn drop ] times
    20 seconds sleep ;

MAIN: main
```
If you are using Windows, you might try this little experiment. Replace the `delay` word with:
```factor
: delay ( -- )
    1000 0 SleepEx drop ;
```
Note how the program now behaves differently. The reason is cooperative multitasking which is much more limited than preemptive one.

### Repeat something until a timeout

This recipe is similar to [[Tips and Tricks/Threads#using-timeouts]], but the quotation doesn't have to cooperate by calling `yield` periodically.

```factor
USING: calendar fry kernel math.order threads ;
IN: examples.threads

: make-timeout-check ( duration -- quot )
    now time+ '[ now _ <=> +lt+ = ] ; inline

: repeat-for ( duration quot -- )
    [ make-timeout-check ] dip while ; inline

IN: scratchpad 3 seconds [ "Three seconds of \"Hi!\"" print ] 
repeat-for
```