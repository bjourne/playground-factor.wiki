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

Extracting the `mid` and `group` is trivial. Just look at the url of the page. `date`, `sender` and `subject` can be extracted using regular expressions, but getting the `body` of the message from this page is more troublesome because it is html formatted. It doesn't look when read, unless it is rendered:

    <div><p>Hi, all<br><br>I can't input Chinese char in factor
    listener,&nbsp; so I do some patch in xim.factor to allow me
    input chinese,<br>the patc....

Usually, when talking about rendering the output is a 2d image. But it is equally valid to talk about rendering to a character array. Like lynx and other text browsers do. Then the above html could be rendered as:

    Hi, all

    I can't input Chinese char in factor listener, ; so I do
    some patch in xim.factor to allow me input chinese,
    the patch include :
    1. Input char from xim server corrently....

So what we will implement is a renderer/converter that will take html mail as input and output a string which is a text version of that mail.
