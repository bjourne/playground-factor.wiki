### Struct contents are volatile

A Factor struct is just a pointer to a memory address in the VM:s address space. Hm there should be a word to get a reference to the `factor_vm` struct somewhere.

### >>-words mutate the tuple

If you have a tuple:

```factor
TUPLE: foo bar baz ;
```
Then:
```factor
1 2 foo boa dup 3 >>bar
```
Will result in the datastack containing two tuple references both pointing to the same tuple. In many languages, tuples are immutable but that is not the case in Factor. Personally, I think it's one of the big design mistakes of the language but that is just how it is. And it is undeniably so that mutability is much better for performance (both memory and speed) than immutable data structures.

### Hashmaps are not ordered

If you do this:
```factor
H{ .... } values
```
You can't expect that the sequence you get out is in the same order every time.