Has three object repositories:

 * Nursery
 * Aging Space
 * Tenured Space

## FAQ (or not)

### How does Factor perform a full garbage collection cycle?

A full collection is performed by the `factor_vm::collect_full` method. First `factor_vm::collect_mark_impl` runs the mark phase.

### How does Factors garbage collectors mark phase work?

The method `factor_vm::collect_mark_impl` implements the mark phase. The member `mark_stack` is a `std::vector<cell>` containing references to marked or live objects.

The vm has two memory heaps, one called the data heap and the other the code heap. `clear_mark_bits` is invoked on the code heap which delegates the work out to its `free_list_allocator`. 

### What does the free list allocator do?
Something with free lists.

### What does the free list do?
Each `free_list_allocator` has a free list tied to itself. It contains 32 (`free_list_count`) vectors which all initially are empty.

### What is the code heap?
It's one of the two main memory heaps in the Factor VM. The size of the heap is given in megabytes by the `code_size` VM parameter. So when Factor starts, it initializes a code heap of that size. By default it is 64 megabytes.

Each code heap has a _segment_ which I think is like a raw memory area.

### Where are the mallocs?

It's in the `segment::segment` constructor. Each platform has its own memory allocation routine. On Windows, it wraps a call to `VirtualAlloc` and on Unix to `mmap`.

See files `vm/os-unix.cpp` and `vm/os-windows.cpp`.



## Links

 * http://useless-factor.blogspot.se/2008/02/quick-intro-to-garbage-collection.html