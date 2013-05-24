_Part 4 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

When coding the other vocabularies, the goal has mostly been to write robust, succint and reusable code. But now it is time to write the words that will become the user interface so the goal changes and we will prioritize user friendliness. We need to provide feedback in the form of error messages when something goes wrong and words that are intuitive to use. 

This part of the application will likely not be very reusable in other projects due to these different constraints. That is ok, because an application that is usable is much better than just having a bunch of reusable code.

## User Friendly Scraping

Let's start on the listener and import some mails from the Factor mailing list into our database:

```factor
```


