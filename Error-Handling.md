This page describes **error handling** in Factor. The errors can be divided into three groups, soft, hard and unrecoverable. 

# Soft Errors

A soft error is one that originates with a call to the [`throw`](http://docs.factorcode.org/content/word-throw,kernel.html) word. You can trigger a soft error easily:

```factor
IN: scratchpad "hello" throw
hello

Type :help for debugging help.
IN: scratchpad 
```

Under the hood, this just calls the `special-object` `ERROR-HANDLER-QUOT`:
```factor
IN: scratchpad "hello" ERROR-HANDLER-QUOT special-object call
hello

Type :help for debugging help.
IN: scratchpad 
```



