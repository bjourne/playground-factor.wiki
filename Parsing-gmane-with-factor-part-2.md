Part 2 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial.

The scraper we will build in this part will scrape urls such as [http://article.gmane.org/gmane.comp.lang.factor.general/6020](http://article.gmane.org/gmane.comp.lang.factor.general/6020) and return mail tuples that we defined in [part 1](Parsing-Gmane-with-Factor-Part-1).

## About pipelines
But first, a small recap. The last thing we wrote in part 1 was the `insert-mail` function so that we could write:
```factor
IN: scratchpad random-mail insert-mail
```
Note how we haven't declared a single variable anywhere, and yet, this piece of code is perfectly readable! _Generate a random mail, then insert it._ The reason is that Factor makes it incredibly easy to create data pipelines. Each part of a Factor program can be seen as a pipe through which data flows:

    ø >> random-mail >> mail
    mail >> insert-mail >> ø

Here, ø means empty. `random-mail` is the start of the pipeline and generates one mail which `insert-mail` consumes and returns empty or ø.



