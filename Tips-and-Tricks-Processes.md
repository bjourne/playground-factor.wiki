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