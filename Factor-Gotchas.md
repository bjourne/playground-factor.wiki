### Struct contents are volatile

A Factor struct is just a pointer to a memory address in the VM:s address space. Hm there should be a word to get a reference to the `factor_vm` struct somewhere.