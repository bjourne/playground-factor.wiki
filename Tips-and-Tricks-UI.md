UI [[Tips and Tricks]].

### Modal Dialog
```factor
USING: accessors fry ui ui.gadgets.editors ui.gadgets.labels
ui.gadgets.worlds ;
IN: examples.ui.modal-dialog

: run-ui ( gadget title -- )
    '[ _ _ open-window ] with-ui ;

: dialog-controls ( -- controls )
    { normal-title-bar close-button dialog-window } ;

: setup-ui ( -- gadget attrs )
    "This is an informative text in the dialog." <label>
    <world-attributes>
        "This window is modal" >>title
        dialog-controls >>window-controls ;

: modal-dialog ( -- )
    setup-ui run-ui ;
```

### Text File Viewer
```factor
USING: accessors fry io.encodings.utf8 io.files kernel ui ui.gadgets.editors
ui.gadgets.scrollers ;
IN: examples.ui.editor

: show-file ( file -- )
    <multiline-editor> { 300 400 } >>pref-dim
    over utf8 file-contents over set-editor-string <scroller>
    swap '[ _ _ open-window ] with-ui ;

IN: scratchpad "/tmp/path.txt" show-file
```

### Tailing a File Into an Editor
This example builds on a previous one and demonstrates how to get `tail -f` output of a file into an editor gadget.
```factor
USING: accessors continuations documents formatting fry io io.encodings.utf8
io. io.monitors io.streams.string kernel sequences strings threads ui
ui.gadgets.editors ui.gadgets.scrollers ;
IN: examples.ui.tail-editor

: safe-next-change ( monitor -- change/f )
    [ next-change ] [ 2drop f ] recover ;

: read-all ( stream -- str )
    <string-writer> [ stream-copy* ] keep >string ;

: doc-append ( doc string -- )
    over doc-string prepend swap set-doc-string ;

: monitor-to-doc ( doc stream monitor -- )
    3dup safe-next-change [
        read-all doc-append monitor-to-doc
    ] [ 3drop 2drop ] if ;

: connect-monitor-to-doc ( doc monitor -- )
    [ path>> utf8 <file-reader> ] keep
    '[ _ _ _ monitor-to-doc ] "Tailer" spawn drop ;

: run-gui ( monitor -- )
    <multiline-editor> { 400 500 } >>pref-dim [
        model>> swap connect-monitor-to-doc
    ] [
        <scroller> swap path>> "Tailing '%u'" sprintf
    ] 2bi '[ _ _ open-window ] with-ui ;

: tail-file-in-window ( fname -- )
    [ f [ run-gui ] with-monitor ] with-monitors ;

IN: scratchpad "/path/to/log.1" tail-file-in-window
```

## Writing GTK Applications
Sometimes you might not want to use Factors cross-platform toolkit and instead write native GTK applications. 

### "Hello, World" in GTK
```factor
USING: alien.c-types alien.data alien.strings
gobject-introspection.standard-types gtk.ffi io.encodings.utf8 kernel
ui.backend.gtk ;
IN: examples.ui.gtk

: start-gtk ( -- )
    0 gint <ref> f void* <ref> gtk_init ;

: connect-signals ( win -- )
    "delete-event" [ 3drop gtk_main_quit t ]
    GtkWidget:delete-event connect-signal ;

: setup-gtk ( -- )
    GTK_WINDOW_TOPLEVEL gtk_window_new
    [
        "Hello, World!" utf8 string>alien gtk_button_new_with_label
        gtk_container_add
    ]
    [ connect-signals ]
    [ gtk_widget_show_all ] tri ;

: main ( -- )
    start-gtk setup-gtk gtk_main ;

MAIN: main
```
