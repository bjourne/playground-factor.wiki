Socket programming [[Tips and Tricks]].

Factor of course has high-level words for working with the Internet. But it also exposes the operating systems raw socket api, untouched. 

### A Simple HTTP Client Using the Low-level Socket API

Note that we need to dynamically lookup either `windows.winsock:send` or `unix.ffi:sendto` to send bytes on the socket. This is because the socket API doesn't work identically on both platforms. Also note that much of the rest of the code is error handling and cleanup. We could omit those bits and get shorter code, but that's cheating so we don't.

```factor
USING: alien.strings byte-arrays continuations fry io.sockets
io.sockets.private kernel sequences system vocabs.parser words ;
IN: examples.sockets.rawhttp

<< os windows? "windows.winsock" "unix.ffi" ? use-vocab >>

: win-send ( s buf len flags -- n )
    "send" "windows.winsock" lookup-word execute( a b c d -- n ) ;

: unix-send ( s buf len flags -- n )
    [ native-string>alien ] 2dip f 0 "sendto" "unix.ffi" lookup-word
    execute( a b c d e f -- n ) ;

: send ( s buf len flags -- n )
    os windows? [ win-send ] [ unix-send ] if ;

: win-close ( socket -- )
    "closesocket" "winsock" lookup-word execute( socket -- n ) drop ;

: unix-close ( socket -- )
    "close-file" "unix" lookup-word execute( fd -- ) ;

: close ( socket -- )
    os windows? [ win-close ] [ unix-close ] if ;

: http ( host -- arr )
    ! Step 1. Resolve the host.
    80 <inet> resolve-host first
    ! Step 2. Create a socket.
    AF_INET SOCK_STREAM IPPROTO_TCP socket
    ! Step 3. Create a ( -- ) cleanup quotation.
    [
        '[ _ close ]
    ]
    [
        ! Step 3. Crete a ( x -- y ) quotation to do the job.
        '[
            _
            ! Step 4. Connect to the host.
            [
                swap make-sockaddr/size connect 0 assert=
            ]
            ! Step 5. Send a GET request
            [
                "GET / HTTP/1.1\r\n\r\n" dup length [ 0 send ] keep
                assert=
            ]
            ! Step 6. Recv data into a byte buffer.
            [
                100 dup <byte-array> swap [ 0 recv ] 2keep swapd
                assert=
            ] tri
        ]
    ] bi
    ! Step 7. Wrap it all in a cleanup-protected context and run.
    swap [ ] cleanup ;
```

### Resolving Host Names
There are two functions in the socket api:s which you can use for hostname resolving; `getaddrinfo` and `gethostbyname`. The latter has several disadvantages and should not be used in production code. But never-the-less here is how you use it:

```factor
: resolve-v2 ( host -- stuff )
    gethostbyname addr-list>> void* deref 0 alien-unsigned-4 inet_ntoa ;
IN: scratchpad "www.factorcode.org" resolve-v1
"166.78.160.216"
```

Here is how `getaddrinfo` is used. 

```factor
DESTRUCTOR: freeaddrinfo

: addrinfo-hints ( -- hints )
    addrinfo <struct>
        IPPROTO_TCP >>protocol
        AF_UNSPEC >>family
        SOCK_STREAM >>socktype ;

: resolve-v1 ( host -- stuff )
    ! host plus three more arguments to getaddrinfo. Note that the
    ! last argument is an output argument to be filled in by the
    ! function.
    f addrinfo-hints { void* } [
        ! Run getaddrinfo and attach a destructor to the allocated
        ! addrinfo.
        [ getaddrinfo 0 assert= ] with-out-parameters &freeaddrinfo
        ! "Cast" it to an addrinfo and follow the path. Kind of like
        ! ptr->ai_addr->sin_addr in C.
        addrinfo memory>struct addr>> sockaddr-in memory>struct addr>>
        inet_ntoa
    ] with-destructors ;
IN: scratchpad "www.factorcode.org" resolve-v1 .
"166.78.160.216"
```
