This is an introductory tutorial to the Factor programming language. It starts of where [Your first program](http://docs.factorcode.org/content/article-first-program.html) ends and shows you how to build a larger multi-vocabulary application in Factor. The tutorial is divided into parts where each part guides you through creating one of the vocabularies.

## Why Factor?

## Finished program
You can check out the finished program by cloning the repository below:

    git clone https://github.com/bjourne/playground-factor

Then enter the gmane directory and run factor like this:

    $ cd playground-factor
    $ FACTOR_ROOTS="." factor

In the listener window that pops up, issue the following commands:
    
    IN: scratchpad USE: gmane.console
    ... stuff loads
    IN: scratchpad USE: math.ranges
    IN: scratchpad init
    Database created.
    IN: scratchpad 6000 6010 [a,b] "comp.lang.factor.general" import
    ... stuff scrolls by

The database is now initialized and 11 mails have been imported. Type `recent` to get a list of them:

    IN: scratchpad recent

## Subsections