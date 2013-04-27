Part 2 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial.

The scraper we will build in this part will scrape urls such as [http://article.gmane.org/gmane.comp.lang.factor.general/6020](http://article.gmane.org/gmane.comp.lang.factor.general/6020) and return mail tuples that we defined in [part 1](Parsing-Gmane-with-Factor-Part-1).

But first, a small recap. The last thing we wrote in part 1 was the `insert-mail` function so that we could write:
```factor
IN: scratchpad random-mail insert-mail
```
Note how we haven't declared a single variable anywhere, and yet, this piece of code is perfectly readable. _Generate a random mail, then insert it._

