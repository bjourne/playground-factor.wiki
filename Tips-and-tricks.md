Some common Factor patterns that are good to know.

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

### Grouping a Sequence
Say you want to reshape a list of 100 numbers into a 10x10 matrix. It's easy using the `group` word:

```factor
: random-matrix ( -- matrix )
    100 [ 100 random ] replicate 10 group ;
```

### Apply a Quotation to Each Cell in a Table
Applying a quotation to each element of a sequence is done easily using the `map` word. But what about a table or matrix? This is one way, assuming we have the `random-matrix` word defined previously:

```factor
IN: scratchpad random-matrix [ [ sq ] map ] map
{
    { 8464 16 1681 3481 1849 6724 3844 1849 8649 484 }
    { 7056 5329 1225 1681 4900 6241 3721 3249 9 1296 }
    { 841 484 5776 1936 900 169 225 2304 49 4356 }
    { 225 2304 676 7225 529 1156 7569 3136 6561 2209 }
    { 625 2809 5041 9604 900 1156 2209 4624 64 400 }
    { 1296 196 400 256 7744 484 9801 6561 8100 3364 }
    { 8281 1681 5776 7744 6241 256 5776 64 1444 4761 }
    { 5476 8649 1444 1089 484 1600 2025 5184 64 0 }
    { 6889 9604 8464 5476 4 1849 9216 3600 1225 4900 }
    { 5929 1 4761 1764 3481 9409 9409 3025 3364 6724 }
}
```



