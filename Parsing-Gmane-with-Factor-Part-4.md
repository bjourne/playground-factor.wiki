_Part 4 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

When coding the other vocabularies, the goal has mostly been to write robust, succint and reusable code. But now it is time to write the words that will become the user interface so the goal changes and we will prioritize user friendliness. We need to provide feedback in the form of error messages when something goes wrong and words that are intuitive to use. 

This part of the application will likely not be very reusable in other projects due to these different constraints. That is ok, because an application that is usable is much better than just having a bunch of reusable code.

## User Friendly Scraping Interface

Let's start on the listener and import some mails from the Factor mailing list into our database:
```factor
IN: scratchpad 10 [1,b] [ "comp.lang.factor.general" parse-mail insert-mail ] map

--- Data stack:
{ 1862 1863 1864 1865 1866 1867 1868 1869 1870 1871 }
```
This approach works, but is flawed in a few ways. First, it is too much to type to be user friendly. Second, it does not provide any feedback - the cursor just sits there for a few seconds until the code completes. Third, it does not handle duplicates so you might get several copies of the same email inserted in the database. And fourth, there is no error handling. Each of these problems will be fixed one at a time.

