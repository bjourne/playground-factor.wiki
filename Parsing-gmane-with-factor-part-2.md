_Part 2 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

The [previous part](Parsing-gmane-with-factor-part-1) left us with a mail database model and some simple functionality to generate data. That was enough to demonstrate the basic model, but to make it more interesting we need to get some real data.

## How All Database-backed Applications Work

_What follows is a digression into philosophy-land. Feel free to skip this section._

After a while, when working on a set of similar problems, some general patterns emerge. Each problem is new, but you start to discern a pattern -- some grand idea that unifies them all. Programmers love that, because if you can figure out what the "general idea" is, then you can reuse your code from old problems to tackle new ones.

For example, the underlying pattern behind every database-backed application is (drumroll)....

 1. Getting data into the database.
 2. Getting data out of the database.

Tada!

This is how every website operates, whether it is a blog, a wiki, social network etc. While it might not seem as a very profound discovery, it has implications for how applications are built. As long as the data model is defined, the code for getting data into the database is completely independent of the code for getting data out of it and showing it to users.

So part 1 laid the foundation by defining the `gmane.db` vocab and the database. We also wrote the word `random-mail` to help us inserting data which is part of step 1. We will work on "upgrading" it to insert real data, all the while ignoring step 2, that is how the data should be displayed.

## The Real Data

The real data is archived mails like [this](http://article.gmane.org/gmane.comp.lang.factor.general/3120) one. The task is to put it into the database, a task that is commonly known as scraping. Note how different parts of that page corresponds to different columns in our mail table:

    3120                      -> mid
    comp.lang.factor.general  -> group
    2009-04-28                -> date
    Caesar Hu <hupeishun@...> -> sender
    XIM patch                 -> subject
    Hi, all I can't input...  -> body

The left side is the values to extract and the right the names of the columns to put them in. Scraping is all about taking the source page and emitting these neat little chunks of data for further processing.









(rework below)


If you are a heavy user of email, you know that mail come in different formats. Some are just plain text, others include fancy colored fonts and even images. The email protocols are incredibly lenient and doesn't impose any conditions on the payload of the message. For example, no one can say that "you're doing it wrong" if you as the payload send the base64-encoded string of a word document. However, even if your mail client supports opening base64-encoded word documents, most others don't and will therefore just see gibberish and won't be able to read your message.

Convention is the only thing that separates a readable email message from an unreadable one. Methods for decoding the content of mails sent in the _de facto_ standardized formats have been built into most mail readers so people expect those formats to be safe to use.

Over time, two formats have become dominant: html formatted and plain text formatted emails. Therefore we need to parse those two formats to display the email that Gmane archives in a good looking way. Plain text can be displayed almost verbatim, but html requires some more tricky parsing to render due to the tags. By the way, in this context I'm using the word render as "show in a tasteful way on some kind of output device." The output device is a text console, and tasteful is what my eyes thinks look good.

## What Exactly Should the Parser Do?
Well, consider the page http://article.gmane.org/gmane.comp.lang.factor.general/3334. Your browser interprets the html markup and displays it nicely on your screen. Our parser should do the same thing, except the output should be printable on a terminal. We would write it like this:

```factor
IN: scratchpad "http://article.gmane.org/gmane.comp.lang.factor.general/3334" http-get nip print
```

And be done with it. The page is successfully downloaded and presented on a console. However, there is lots of html tags and other gunk in there so the "tastefullness" value of the output is very low. Increasing it is what this part is all about.

### Identity Transforms and Null Objects

Can the above print word be said to render the html? I definitely think so. Think of it as applying the identity transform or using a null renderer.

## A Less Naive Renderer

Using words from [`html.parser`](http://docs.factorcode.org/content/vocab-html.parser.html) we can considerably improve the prevous null renderer by parsing the html page into a tag [`vector`](http://docs.factorcode.org/content/vocab-vectors.html), then strip of all non-text tags and concatenate all remainder tags. [`scrape-html`](http://docs.factorcode.org/content/word-scrape-html,html.parser.analyzer.html) in [`html.parser.analyzer`](http://docs.factorcode.org/content/vocab-html.parser.analyzer.html) creates the vector:

```factor
IN: scratchpad "http://article.gmane.org/gmane.comp.lang.factor.general/3334" scrape-html nip

--- Data stack:
V{ ~tag~ ~tag~ ~tag~ ~tag~ ~tag~ ~tag~ ~tag~ ~tag~ ~tag~ ~tag~...
```

A `filter` and a `map` gives us a list of strings that we then `concat` together and print:

```factor
IN: scratchpad "http://article.gmane.org/gmane.comp.lang.factor.general/3334" scrape-html nip
    [ name>> text = ] filter [ text>> ] map concat print

    Gmane -- Got a computed value where a literal quotation was expected  inline  not working
... rest of output omitted for brevity...
```
It's much better than before but still not very good. Too many blank lines and the formatting of the mail isn't preserved. For example, try the method on this mail: http://article.gmane.org/gmane.comp.lang.factor.general/6279.