Part 1 of the [Parsing Gmane with Factor](Parsing-gmane-with-Factor) tutorial.

_Much of the information from this part comes from the [Factor/DB](http://concatenative.org/wiki/view/Factor/DB) page on the Concatenative Wiki which you probably ought to read before this._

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
    ````

