Here is an explanation of how Factor generates assembly code for alien
FFI calls. It's very complicated and a lot of code is generated. Take
for example the `sk_value` word:

```factor
IN: scratchpad \ sk_value see
USING: alien.c-types alien.syntax ;
IN: openssl.libssl
LIBRARY: libssl FUNCTION: void* sk_value
    ( _STACK* s, int ) ) ; inline
```

It's assembly code can be dumped

```factor
IN: scratchpad \ sk_value disassemble
00007f627b5e86b0: 89054ac917ff          mov [rip-0xe836b6], eax
00007f627b5e86b6: 4883ec18              sub rsp, 0x18
00007f627b5e86ba: 4983c708              add r15, 0x8
.... and so on ...
00007f627b5e87da: 0000                  add [rax], al
00007f627b5e87dc: 0000                  add [rax], al
00007f627b5e87de: 0000                  add [rax], al
```

Below I will explain what the purpose of each group of assembly
instructions are:

Object Allocation
-----------------
```asm
lea rcx, [r13+0x10]
```

Register r13 always holds a pointer to the running VM. So this
instruction loads the address to the second field of the VM struct
into the rcx register. That happens to be the `nursery_space`.

```asm
mov rbx, [rcx]
```

The pointer is dereferenced which puts the value of the first field of
`nursery_space` into rbx. Since `nursery_space` is a `bump_allocator`
that field is called `here`.

```asm
add rbx, 0x30
cmp rbx, [rcx+0x10]
jle 0x7f627b5e8780 {skip-minor-gc}
```

(Actually, the disassembly doesn't show jump labels like I've added
above, but I'm adding them here for clarity.)

Now it gets interesting. The first instruction just adds 48 to rbx,
the second compares that sum to the third field of the
`bump_allocator` the rcx register references -- `end`. These five
instructions corresponds with this C code:

```c
if (vm->nursery.here + 0x30 <= vm->nursery.end) {
    ...
} else {
    ...
}
```

The assembly code continues with the branch taken if the condition is
*not* true:

```asm
mov rcx, [r13]
```

The first field of the VM is the `context` which is now pointed to by
rcx. It's like a stash where you save stuff.

```asm
lea rbx, [rsp-0x8]
```

Not sure about this, I think it loads the return address of the
current procedure.

```asm
mov [rcx], rbx
mov [rcx+0x10], r14
mov [rcx+0x18], r15
```

r14 points to the datastack and r15 to the retainstack. So stuff is
stashed away in the `context`.

```asm
call 0x7f627aebd530 (minor-gc)
```

Performs a small garbage collection cycle. If you combine these
assembly instructions with the previous ones you get this C code:

```c
if (vm->nursery.here + 0x30 <= vm->nursery.end) {
    vm->context->callstack_top = ret_addr;
    vm->context->datatack = datastack;
    vm->context->retainstack = retainstack;
    minor_gc();
} else {
    ...
}
```

```
skip-minor-gc:
```

(Again: jump label inserted for clarity.)
