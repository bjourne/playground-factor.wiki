Process management [[Tips and Tricks]]:

### Running a process and collecting its output
Say you want to get a diff from a git respository:

```factor
IN: "/path/to/git-repo" [ "git diff" utf8 [ lines ] with-process-reader ] with-directory
```
