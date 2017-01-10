Filesystem [[Tips and Tricks]].

### Reading from a file into a struct ###
For example, you might want to read a GIF files header into a struct. Your struct might look like this:
```factor
STRUCT: gif-header
    { id char[6] }
    { width ushort }
    { height ushort } ;
```
Then just open the file and use `read-struct`:
```factor
"/path/to/file.gif" binary [ gif-header read-struct ] with-file-reader .
S{ gif-header
    { id char-array{ 71 73 70 56 57 97 } }
    { width 230 }
    { height 334 }
}
```

### Show the File Size(s) of a File
This code shows two values, the file size in bytes and how many bytes it occupies on disk:
```factor
IN: USE: io.files.info
IN: "resource:basis/io/files/info/info.factor" file-info [ size>> ] [ size-on-disk>> ] bi
```

### Find Files in a Directory Tree
Say you want to find all .factor-files in a tree:
```factor
IN: USE: io.directories.hierarchy
IN: "." directory-tree-files [ ".factor" tail? ] filter
```
#### Finding Files and Filtering by Size
Here is a little more involved example; listing all .factor-files in a directory tree, filter out those larger than 30kb in size and showing the result in a nice table:

```factor
: ensure-username ( username/f -- username' )
    "Unknown user" or ;
```

```factor
USING: io.directories.hierarchy io.files.info ;

: big-factor-files ( tree -- )
    dup directory-tree-files [ 
        append-path dup file-info size>> 2array 
    ] with map 
    [ first2 [ ".factor" tail? ] [ 30000 > ] bi* and ] filter 
    [ second neg ] sort-with simple-table. ;
```
#### More Finding and Filtering
Another variant, finding all .factor files which are not tests nor docs and whose base name does not match the directory they are placed in:

```factor
! all files
"." directory-tree-files 
! only factor files
[ ".factor" tail? ] filter 
! except tests and docs
[ file-stem [ "-tests" tail? ] [ "-docs" tail? ] bi or ] reject 
! and only if the directory's base name mismatches the files
[ [ parent-directory file-stem ] [ file-stem ] bi = ] reject
```

#### Filtering Based on File Contents
```factor
"resource:" [ 
    "." directory-tree-files 
    [ "summary.txt" tail? ] filter 
    [ utf8 file-lines length 1 > ] filter 
] with-directory
```
This lists all `summary.txt` files which contain more than one line of content.

### Tailing a file
Running `tail -f /var/log/logfile.1` is common for system administration tasks. Here is how you create a tail utility in Factor:

```factor
USING: accessors io io.encodings.utf8 io.files io.monitors kernel namespaces ;
IN: examples.files.tail

: emit-changes ( monitor -- )
    dup next-change drop
    input-stream get output-stream get stream-copy* flush
    emit-changes ;

: seek-input-end ( -- )
    0 seek-end input-stream get stream>> stream-seek ;

: tail-file ( fname -- )
    [
        dup f <monitor> swap utf8 [
            seek-input-end emit-changes
        ] with-file-reader
    ] with-monitors ;
```

It will probably only work on Unixes and not Windows.
