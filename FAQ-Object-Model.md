[[FAQ]] about Factor's **object model**

**How does Factor figure out the size of a tagged pointer?**

#### What is a cell?

A cell is a `uintptr_t`, an int the same size as a machine pointer.

##### moo

###### boo