Process management [[Tips and Tricks]]:

### Running a process and collecting its output
Say you want to get a diff from a git respository:

```factor
"/path/to/git-repo" [ 
    "git diff" utf8 [ lines ] with-process-reader 
] with-directory
```

### Collecting the first N lines of output from a process
This is a much harder problem than the previous one. Especially if we consider that the process might not terminate "by itself" at all.

```factor
: wait-for-process/timeout ( process timeout -- status/error )
    over set-timeout [ wait-for-process ] [ nip ] recover ;

: with-process-reader/timeout ( desc encoding quot -- )
    [ <process-reader*> ] dip swapd with-input-stream swap
    5 seconds wait-for-process/timeout ; inline

IN: scratchpad "c:/p/c/c/writer/build/writer.exe" utf8 
[ readln readln 2array ] with-process-reader/timeout
```