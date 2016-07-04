Web programming [[Tips and Tricks]]. This page is for Factor's high-level http and html facilities, for low-level stuff see [[Tips and Tricks/Sockets]].

### Stopping all running servers
```factor
all-servers [ stop-server ] each
```

### Serving a static directory
```factor
"/tmp/" <static> t >>allow-listings main-responder set 8080 httpd
```


### Serving a 301 redirect

```factor
USING: http.server http.server.dispatchers http.server.redirection 
namespaces ;
IN: examples.web.redirect

: do-redirect ( -- responder )
    "http://www.google.com" <permanent-redirect> 
    <trivial-responder> ;

: run-redirect ( -- )
    dispatcher new-dispatcher
    do-redirect "" add-responder
    main-responder set-global ;
```

### Rendering a Chloe template to a string

```factor
USING: arrays assocs html.forms html.templates html.templates.chloe
io.streams.string kernel furnace.utilities ;
IN: examples.web.chloe-tostring

: template-abs-path ( namebase -- path )
    \ template-abs-path swap 2array resolve-template-path ;

: chloe>string ( template vars -- str )
    begin-form [ swap set-value ] assoc-each <chloe>
    [ call-template ] with-string-writer ;
```

To run this code, you need to have a template in the same directory as the `chloe-tostring.factor` file. It could look like this, `tostring.xml`:

```xml
<?xml version='1.0' ?>
<t:chloe xmlns:t="http://factorcode.org/chloe/1.0">
  <h1>Batch rendered Chloe-template</h1>
  <dl>
    <dt>Name</dt><dd><t:label t:name="name"/></dd>
    <dt>Age</dt><dd><t:label t:name="age"/></dd>
  </dl>
</t:chloe>
```
then:
```factor
IN: scratchpad "tostring" template-abs-path 
{ { "name" "Björn" } { "age" 31 } } chloe>string print
<?xml version="1.0" encoding="UTF-8"?>

  <h1>Batch rendered Chloe-template</h1>
  <dl>
    <dt>Name</dt><dd>Björn</dd>
    <dt>Age</dt><dd>31</dd>
  </dl>
```

### Responding with a Chloe template

```factor
USING: accessors furnace.actions html.forms http.server
http.server.dispatchers http.server.responses namespaces ;
IN: examples.web.chloe-template

TUPLE: template-app < dispatcher ;

: <index-action> ( -- action )
    <page-action>
        [ "hello there" "content" set-value ] >>init
        { template-app "index" } >>template ;

: run-site ( -- )
    dispatcher new-dispatcher
    <index-action> "" add-responder
    main-responder set-global ;
```

