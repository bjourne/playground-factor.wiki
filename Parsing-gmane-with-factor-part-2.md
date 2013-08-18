_Part 2 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial._

The [previous part](Parsing-gmane-with-factor-part-1) left us with a mail database model and some simple functionality to generate data. That was enough to demonstrate how the database should work, but to make it more interesting we need to get some real data.

## The Real Data

The real data is archived mails like [this](http://article.gmane.org/gmane.comp.lang.factor.general/3120) one. The task is to put it into the database, a task that is commonly known as scraping. Note how different parts of that page corresponds to different columns in our mail table:

    3120                      -> mid
    comp.lang.factor.general  -> group
    2009-04-28                -> date
    Caesar Hu <hupeishun@...> -> sender
    XIM patch                 -> subject
    Hi, all I can't input...  -> body

The left side is the values to extract and the right the names of the columns to put them in. Scraping is all about taking the source page and emitting these neat little chunks of data for further processing.

Extracting the `mid` and `group` is trivial. Just look at the url of the page. `date`, `sender` and `subject` can be extracted using regular expressions, but getting the `body` of the message from this page is more troublesome because it is html formatted. It doesn't look good when read, unless it is rendered:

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

Since that is a pretty difficult problem we will divide it into smaller subtasks and create one vocabulary for each one. See the wiki pages below for how those vocabularies should be created.

* [Part 2a: Adding Container Contexts to HTML Tags](Parsing-Gmane-with-Factor-Part-2a)
* [Part 2b: Reflowing Text and Quoting](Parsing-Gmane-with-Factor-Part-2b)
* [Part 2c: Putting it Together](Parsing-Gmane-with-Factor-Part-2c)





*Rework below?*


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

Extracting the `mid` and `group` is trivial. Just look at the url of the page. `date`, `sender` and `subject` can be extracted using regular expressions, but getting the `body` of the message from this page is more troublesome because it is html formatted. It doesn't look good when read, unless it is rendered:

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



## Reflowing Text

A different, but related problem to rendering html is reflowing long paragraphs of text. Well-written html doesn't include explicit line breaks and instead rely on the renderer to reflow the text into the element's allocated space. Since there are no explicit line breaks, the text can fill the available space regardless of font choice and font size.

Terminals usually don't support word-wrapping text, so long lines look like this:

```factor
IN: scratchpad 50 [ 10 random random-ascii ] replicate " " join print
lfjfej ijen xpojsh rlnfy bmefvcwnk vxc pl udwuvhuh i mhsm mwjlu gpzpkxhrc hkgddfny zups zjkcki gcqhob h tnwdqu tyh ahnyykv huf powchebc as fhkxxz twktqtnlf hbp ds vofx xwoz tihcsgoys  tpll ebfkqpmig sxzayj zyjsn yrjtce mp jrgzdirsi phhokacf dwkiuir o g lfesqir erhge pl ain ffiyajl edwiuja bl
```

Therefore because the program will output to a terminal we need to implement word-wrapping ourselves.

### Quoting

Similarily, quoting in html mails is done with the `<blockquote>` tag, but we will instead convert that to the "old-school" style of prefixing each line with a number of `>` characters equal to the nesting depth of the text. Both quoting and line-breaking paragraphs are implemented in this micro (only 11 code lines) vocabulary:

```factor
USING: fry kernel sequences splitting unicode.categories wrap.strings ;
IN: gmane.html2text.paragraphs

CONSTANT: line-width   78
CONSTANT: quote-string " > "

: string-prefix ( quote-level str -- prefix )
    [ blank? not ] split1-when drop
    [ [ quote-string ] replicate concat ] dip append ;

: wrap-string2 ( string width indent -- newstring )
    [ wrap-indented-string ] [ '[ _ ] ] bi when-empty ;

: line>string ( quote-level str -- str' )
    [ string-prefix ] keep line-width rot wrap-string2 ;
```
The vocabulary name is nested three levels. So the code should be written in a file `paragraphs.factor` contained by the directory `paragraphs` in directory `html2text` in another directory `gmane`.

Suppose we have some paragraph with four levels of quoting, here is how it would look like formatted by `line>string`:

```factor
IN: scratchpad 4 50 [ 10 random random-ascii ] replicate " " join line>string print
 >  >  >  > q kkuvtagmq nlhcpys npsphbp ead znvnmsqz mjzx niarzmg oruuk
 >  >  >  > tdefilqys akw cppab mlifdne x wfblzn djuek zczlw wje zlqcifuj tjc
 >  >  >  > ryw nvt jc mlz ejletcgn yozu xny fgz hon eqgzu lhjct rktbgu dpcza
 >  >  >  > vzgdv fwisae hohwmp tcbmq q carq vl klqba kzkekkyj ezr
```

Also try this line which generates a random sequence of pairs of quote levels and paragraph strings and feeds it to `line>string`:

```factor
IN: scratchpad 3 [ 3 random 50 [ 10 random random-ascii ] replicate " " join 2array ] replicate [ first2 line>string ] map "\n\n" join print
 >  > zvuhgjutr qoqjgqke pkehnbljj w ziakcir ekgplszfs ubefjdv yscvzgkb gufqu
 >  > l ofcfsbyzp j qhwykmx b ytti arrxvfc vdz yosnagflw vpfxjdx cjfgnmln
 >  > ierlyzj zjllclxsq nwaowza zrpapc pxmcmbd si jnp at nfqewb cteo zyospzy
 >  > cqbpceex wur qvhu oomd epg texh vzop nfoa ggsicbwvk lnttejtk dzy rzvtedm
 >  > mwbrfklbo ujiivsg

qtntukpbn mbkwvy cjua ibln xvhgsp qlyrnypf onqi u wb kbs fxprjlh spgz q bcpgk
qhops rfzrrtk a zgkevgiuz tghkgs vpexacrgk wjeopmqp tz gzwve xkdy cdqjxrml
howozjuyr qy tqkhz jbnv frosa cyey bdbbt v ykoynvd uwzj okjfpjqp gmilleyd
cqwkdj rxxv kxyvr xcckx wty xmwhp urzegule b

 > rzk cqboqdifn cdukupnij velgrwnen vyhaad nudgux vlh ggjqs mmo nas acmksa
 > ez yt olaunhnt lkfsdlzv nexuk bgfuondtj jct zx hlusy mtztvcece vftrp ydiqa
 > hnabmvmex hyyjm bwx z f eyizwf jeft gyctx jpkz mapl arx rqhq sfqhvk bkwsth
 > soona f l wnek jbio qeuh r kmvtofdcj
```

Looks almost like a real plain text email, doesn't it? Now all that is left is to parse the html source into a sequence of quote level and string pairs because all the other pieces of the puzzle are in place.
