[[FAQ]] about Factor's **object model**

#### How does Factor figure out the size of a tagged pointer?

First it dereferences that pointer and follows it. The first byte it points to is the *object header*.

#### What is a cell?

A cell is a `uintptr_t`, an int the same size as a machine pointer.

