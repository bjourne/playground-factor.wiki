Part 3 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial.

In [part 1](Parsing-Gmane-with-Factor-Part-1) we defined the database and in [part 2](Parsing-gmane-with-factor-part-2), the structure for populating it from http urls. One of the remaining tasks is deciding how we will display data to the user in a tasteful way. The problem can be demonstrated with this line of code:
```factor
IN: scratchpad 10 [ random-mail ] replicate

--- Data stack:
{ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~...
IN: scratchpad 
```
It's the default way Factor displays a list of tuples and it isn't very user friendly. Since it is a list of mails, a nice way to display it would be to show it as a table like an e-mail client would do.

## Pretty-printing Sequences of Tuples
A common dilemma in software engineering is asking and answering the question _how general should the solution be?_ In the above example, we have a sequence of exactly 10 mail tuples so we could theoretically write a function called `pretty-print-10-mail-tuples` that only works when the number of tuples is exactly 10. However, that is probably too specific and it would make sense to use the same code whether the sequence length is 10, 0, 5 or 50.

But we can go one step further and write code to handle both sequences of any length and tuples of any type, not just mail tuples! Likely, that involves writing more code but code that can be reused in a wide number of situations.