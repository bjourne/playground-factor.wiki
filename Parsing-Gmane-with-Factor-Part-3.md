Part 3 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial.

In [part 1](Parsing-Gmane-with-Factor-Part-1) we defined the database and in [part 2](Parsing-gmane-with-factor-part-2), the structure for populating it from http urls. One of the remaining tasks is deciding how we will display data to the user in a tasteful way. The problem can be demonstrated with this line of code:
```factor
IN: scratchpad 10 [ random-mail ] replicate

--- Data stack:
{ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~...
IN: scratchpad 
```
It's the default way Factor displays a list of tuples and it isn't very user friendly. Since it represents a list of mails, a nice way to display it would be to show it as a table like an e-mail client would do.

## Pretty-printing Sequences of Tuples
A common dilemma in software engineering is asking and answering the question _how general should the solution be?_ In the above example, we have a sequence of exactly 10 mail tuples so we could theoretically write a function called `pretty-print-10-mail-tuples` that only works when the number of tuples is exactly 10. However, that is probably too specific and it would make sense to use the same code whether the sequence length is 10, 0, 5 or 50.

But we can go one step further and write code to handle both sequences of any length and tuples of any type, not just mail tuples! Likely, that involves writing more code but code that can be reused in a wide number of situations. Thinking further in that direction here is how we could declaratively describe how the mail tuple table should look:

```factor
: mail-format ( -- alist )
    {
        { "id" 7 t db-assigned-id>string }
        { "mid" 5 t number>string }
        { "group" 20 f >string }
        { "date" 8 f timestamp>ymd }
        { "sender" 20 f >string }
        { "subject" 30 f >string }
    } ;
```

This data structure is a Factor sequence containing six sequences of length four and represents a table with six columns. The first column is the "id" column which should be exactly 7 characters wide and right-aligned. The next column is "mid", also right aligned. "group" has width 20 and is left-aligned (that is what the f means). The last item of each sequence of four is a word that will be used to convert the data in the tuple slot to a string.

Next, we need to actually write the function that will take a proper sequence of tuples and the format above to produce a good looking table:

```factor
IN: scratchpad 10 [ random-mail ] replicate mail-format pretty-table
... show expected output here
```
But first, we need to create some utility functions.

### Dynamic printf
It so happens that Factor's support for printf-style formatted output is fairly weak. Almost surely will it be corrected in the future and it is one of those flaws you just have to get used to live with when using a young language. For now just create a vocabulary called `gmane.formatting` with the following contents:

```factor
USING:
    calendar.format
    combinators
    formatting
    kernel
    formatting.private
    fry
    io io.streams.string
    math.parser
    sequences
    strings
    ;
IN: gmane.formatting

: printf>write-quot ( quot -- quot' )
    {
        { [ dup string? ] [ '[ _ ] ] }
        { [ dup [ "%" ] = ] [ '[ _ first ] ] }
        [ '[ unclip @ ] ]
    } cond [ write ] append ;

: vprintf ( seq format -- )
    parse-printf reverse [ first printf>write-quot ] map
    compose-all call( x -- x ) drop ;

: vsprintf ( seq format -- str )
    [ vprintf ] with-string-writer ;
```
This tutorial is to short to explain how this pretty dense code works. It also reaches into undocumented internal parts of Factor (the `formatting.private` import) which is to be avoided but sometimes is necessary. However, you can experiment with it in the listener to get a feel for how it works:
```factor
IN: scratchpad "subject" { t 20 } first2 [ "" "-" ? ] dip 2array "%%%s%ds\n" vsprintf printf
             subject
IN: scratchpad "subject" "%20s\n" printf
             subject
```
Note how `vsprintf` allows you to construct format strings on the fly which normally would be impossible with `printf`.


