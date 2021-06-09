## Abstracting away locks from the shared::mutex locked, map implementation to a fine grain locked singly linked list.

One of our driving design decisions for the concurrent map was to specify the bucket as the unit of data for locking. On careful inspection, we observe that we can further enable concurrency by using a custom thread-safe, fine grain locked data structure for our buckets.

Let us consider our options:
- a vector
- a singly linked list

As mentioned previously, since a vector is a random access data structure, we need to obtain a lock on the entirety of the vector for maintaining data consistency.

That leaves us with our only option, singly-linked lists. Before we discuss how to make it thread-safe, let us decide the operations we need to support for the list:
- Addition of elements. `O(1)` time addition at the head with `push_front()` will do.
- A means to traverse along the list. A `for_each()` function that accepts a lambda to operate on the traversed elements is perfect.
- Element lookup. `find_first_if()` takes a predicate lambda for selecting elements and returns a shared_ptr to the element.
- Element deletion. `remove_if()` takes a predicate lambda for selecting elements and deletes them from the list.

Now let's design the data structure.