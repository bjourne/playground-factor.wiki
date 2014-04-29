Has three object repositories:

 * Nursery
 * Aging Space
 * Tenured Space

# FAQ (or not)

## How does Factor perform a full garbage collection cycle?

A full collection is performed by the `factor_vm::collect_full` method. First `factor_vm::collect_mark_impl` runs the mark phase.

# Links

 * http://useless-factor.blogspot.se/2008/02/quick-intro-to-garbage-collection.html