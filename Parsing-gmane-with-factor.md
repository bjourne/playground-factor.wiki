This is an introductory tutorial to the [Factor](http://factorcode.org/) programming language. It starts of where [_Your first program_](http://docs.factorcode.org/content/article-first-program.html) ends and teaches you how to build a larger multi-vocabulary application in Factor. The tutorial is divided into four main parts where each part guides you through creating one of the vocabularies that the program consists of. 

## Why Factor?
Because learning a new language that is foreign to most mainstream languages is heaps of fun! Factor's syntax is not similar to Java, C#, Python, Haskell Erlang, Lisp or any popular language. Perhaps one could describe it as lisp-like without the annoying parentheses. It's semantics is strongly, dynamically typed and functional like Haskell but skipping the variable names.

Factor is stack-based like Forth, but that's is where the similarities ends. Factor is functional (although not purely functional) and high-level, Forth is low-level and imperative. It's most important feature is being concatenative like [J](http://www.jsoftware.com/) and APL. 

Thanks to its concatenative and postfix nature, it requires amazingly short code to express algorithms that would be much longer in other languages. 

Postfix also means it lends itself very well to interactive experimentation. You can develop your code as a single line on the listener, then when you're done just copy-paste it into your vocabulary and give it a name. 

See also [Why Concatenative Programming Matters](http://evincarofautumn.blogspot.se/2012/02/why-concatenative-programming-matters.html)

### Why Not Factor?
It is more of an underdog than even Clojure. I don't think there even exist a O'Reilly Factor book yet. Your next professional job is unlikely to be as a Factor programmer. 

Factor forces you to write code in point-free style. It is different and, initially, very difficult to do. Kind of how it is hard to correctly use functional constructs like `map` and `reduce` before you get used to them. There is a pain period which one has to go through. 

Stable version of Factor is at 0.96 so there is not even a 1.0 release yet. Therefore it is pretty likely that code you write today will not work in the future because breaking changes may be introduced in Factor itself or its standard library.

## Typographical Conventions and Factor Specific Terms
Factor makes it easy to interactively experiment using its _listener_ which is what its interactive interpreter is called. In other languages it is known as a [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop). Snippets you are supposed to type into the listener looks like this:
```factor
IN: scratchpad 10 iota [ sq ] map 

--- Data stack:
{ 0 1 4 9 16 25 36 49 64 81 }
IN: scratchpad 
```
`IN: scratchpad` is the default prompt. The `10 iota [ sq ] map` is the string to be entered and the text after is what the listener replies with. All other code examples are meant to be placed inside a vocabulary. A vocabulary is the same thing as a Factor module which just is a source file with the .factor extension. I consider the terms vocabulary and module synonyms and will use them interchangeably, though "module" may be more familiar to programmers coming from other languages. 

It is the same with _word_ and _function_.  

## About the Program
The program we will build is a simple scraper that scrapes the [Gmane mailing list archive](http://gmane.org/) and stores the mails in a [SQLite](http://www.sqlite.org/) database. A presumptive user can then read the scraped emails from within Factor's listener.

Gmane already has a great web interface, so the program isn't very practical, but it demonstrates some important concepts with which one could writer a scraper for any other site:

* How to scrape html pages
* How to query a database
* How to do text formatting

## Finished Result
You can check out the finished program by cloning the repository below:

    git clone https://github.com/bjourne/playground-factor

Then enter the gmane directory and run factor like this:

    $ cd playground-factor
    $ FACTOR_ROOTS="." factor

In the listener window that pops up, issue the following commands:
    
```factor
IN: scratchpad USE: gmane.console
... stuff loads
IN: scratchpad USE: math.ranges
IN: scratchpad init
Database created.
IN: scratchpad 6000 6010 [a,b] "comp.lang.factor.general" import
... stuff scrolls by
```

The database is now initialized and 11 mails have been imported. Type `recent` to get a list of them:

    IN: scratchpad recent

If everything works, you should get a table showing mails sent to Factor's mailing list. Type `10 read` to read one of them:

    IN: 11 read

Factor will ask you what read word you want to use, choose the one in the `gmane.console` vocabulary. You should see the same mail that gmane has archived on this url [http://article.gmane.org/gmane.comp.lang.factor.general/6010](http://article.gmane.org/gmane.comp.lang.factor.general/6010).

See [Missing sqlite3_open](Parsing-Gmane-with-Factor-Part-1#missing-sqlite3_open) if Factor fails to load SQLite.

## Subsections

* [Part 1: Creating the Database](Parsing-Gmane-with-Factor-Part-1)
* [Part 2: Writing a Scraper](Parsing-Gmane-with-Factor-Part-2)
* [Part 3: Formatting Output](Parsing-Gmane-with-Factor-Part-3)
* [Part 4: Creating a Command Interface](Parsing-Gmane-with-Factor-Part-4)