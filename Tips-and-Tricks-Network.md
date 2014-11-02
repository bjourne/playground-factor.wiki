Network programming [[Tips and Tricks]]. This page is for Factor's high-level networking primitives, for low-level stuff see [[Tips and Tricks/Sockets]].

### Running a HTTP server in the foreground

### A HTTP server that serves a 301 redirect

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