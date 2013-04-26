Part 1 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial.

_Much of the information for this section comes from the [Factor/DB](http://concatenative.org/wiki/view/Factor/DB) page on the Concatenative Wiki which you probably ought to read before this._

In this part, we'll write a vocabulary (that's Factor lingo for module) to interact with a simple SQLite database. We'll also define a mapping between the database table and Factor's tuple objects.

## Making sure SQLite works

Create a new vocabulary with the path `gmane/db/db.factor` with the following contents:
    
```factor
USING:
    db db.sqlite
    kernel ;
IN: gmane.db

: with-mydb ( quot -- )
    "gmane.db" <sqlite-db> swap with-db ; inline
```

If you are using emacs and [FUEL](http://concatenative.org/wiki/view/Emacs%20Integration), you can compile the vocabulary by first typing `C-c C-z` to run factor and then `C-c C-k` to compile. You should get a message in the mini-buffer that indicates whether the compilation succeded or not.

After you've ensured that it compiles switch to the listener with `C-c C-z` and type:

```factor
IN: scratchpad USE: gmane.db
IN: scratchpad [ ] with-mydb
IN: scratchpad    
```