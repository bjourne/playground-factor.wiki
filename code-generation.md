Here is an explanation of how Factor generates assembly code for alien
FFI calls. It's very complicated and a lot of code is generated. Take
for example the `sk_value` word:

    IN: scratchpad \ sk_value
    USING: alien.c-types alien.syntax ;
    IN: openssl.libssl
    LIBRARY: libssl FUNCTION: void* sk_value
        ( _STACK* s, int ) ) ; inline
