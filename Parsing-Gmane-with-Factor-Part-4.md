_Part 4 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

When coding the other vocabularies, the goal has mostly been to write robust, succinct and reusable code. But now it is time to write the words that will become the user interface so the goal changes and we will prioritize user friendliness. We need to focus on providing feedback in the form of error messages when something goes wrong and words that are intuitive to use. 

This part of the application will likely not be very reusable in other projects due to these different constraints. That is ok, because an application that is usable is much better than just having a bunch of reusable code.

## User Friendly Scraping Interface

Let's start on the listener and import some mails from the Factor mailing list into our database:
```factor
IN: scratchpad 10 [1,b] [ "comp.lang.factor.general" parse-mail insert-mail ] map

--- Data stack:
{ 1862 1863 1864 1865 1866 1867 1868 1869 1870 1871 }
```
This approach works, but is flawed in a few ways. First, it is too much to type to be user friendly. Second, it does not provide any feedback - the cursor just sits there for a few seconds until the code completes. Third, it does not handle duplicates so you might get several copies of the same email inserted in the database. And fourth, there is no error handling. Each of these problems will be fixed one at a time.

### Importing Without Duplicates
Let's see what we can do about the duplicates. Note that the example code above always generates the same sequence of mids from 1 to 10 which leads to the same mails being scraped. Instead we want to express "import the next N mails not yet imported in this newsgroup." 

```factor
: next-mids ( n group -- seq )
    '[ _ mail-exists? not ] [ 1 lfrom ] dip lfilter ltake list>array ;
```
This is a fitting problem to solve using lazy lists. The expression `1 lfrom` creates an infinite list of all natural numbers. Then the fry expression `'[ _ mail-exists? not ]` creates a filter to throw away those numbers representing imported mails and finally, we take the first n elements from the lazy list and convert it back to an array. 

Our initial mail import expression can be rewritten with `next-mids`:

```factor
IN: scratchpad 10 "comp.lang.factor.general" [ next-mids ] keep '[ _ parse-mail insert-mail ] map

--- Data stack:
{ 2072 2073 2074 2075 2076 2077 2078 2079 2080 2081 }
```
Repeated invocations will import the next ten mails in group always avoiding already imported ones.
