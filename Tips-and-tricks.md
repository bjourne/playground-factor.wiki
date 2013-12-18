Some common Factor patterns that are good to know.

### Fallback for Missing Value

Suppose you have a value that may be false. Such as a string which represents the username or is false if no user has logged in. Then you can coerce the value to a string like this:

```factor
: ensure-username ( username/f -- username' )
    dup "Unknown user" ? ;