Part 3 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial.

In [part 1](Parsing-Gmane-with-Factor-Part-1) we defined the database and in [part 2](Parsing-gmane-with-factor-part-2), the structure for populating it from http urls. One of the remaining tasks is deciding how we will display data to the user in a tasteful way. The problem can be demonstrated with this line of code:

```factor
IN: scratchpad 10 [ random-mail ] replicate

--- Data stack:
{ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~ ~mail~...
IN: scratchpad 
```