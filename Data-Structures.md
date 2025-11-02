
---

:construction: Under construction

---

# Memory Pool

Whenever possible, specifically when multiple of the same type of object needs to be allocated and free'd often, a memory pool in [`pool.h`](https://github.com/cellos51/balatro-gba/blob/main/include/pool.h) is provided. It provides `malloc` and `free` replacements in the form of:

**`POOL_GET`**: Get memory from an object pool 
**`POOL_FREE`**: Free an object back to the pool 

A bitset is provided in `bitset.h` to track which items in the memory pool are free or in-use.

![memory_pool_tiny](https://github.com/user-attachments/assets/a58fb0e7-6889-4b5d-ae32-56cd99802c08)

# List 

## Structure

[`list.h`](https://github.com/cellos51/balatro-gba/blob/main/include/list.h) provides simple implementation of a doubly-linked list. 
- A `ListNode` struct points to it's next and previous entries.   
- A `List` contains pointers to the `head`/`tail` `ListNode`s. Which are considered the **front** and **back** respectively.
- If a `ListNode` pointer is NULL, it is considered an empty entry.

```c
typedef struct ListNode;
struct ListNode
{
    ListNode* prev;
    ListNode* next;
    void* data;
};

/**
 * @brief A doubly-linked list
 */
typedef struct List
{
    ListNode* head;
    ListNode* tail;
} List;
```

You can derive the some state of the `List`/`ListNode` by which pointers are NULL: 

**ListNode** characteristics:
| `next` | `prev` | What it means |  
| - | - | - |
| NULL | NULL | Only entry in `List`
| NULL | valid | At the end of the `List`
| valid | NULL | At the beginning of the `List`
| valid | valid | Somewhere in the middle of the list

Additionally, when a `List` has a NULL `head` and/or `tail`, it is an empty list.

## Example of Pushing to front and back of list

Starting with a `List` with 3 entries:

![push_start](https://github.com/user-attachments/assets/1c3ed20c-bc56-4610-893a-1fbfb78ab654)

Then, using `list_push_front` to prepend the **`ptr4`** data to the list:

![push_front](https://github.com/user-attachments/assets/e01125b6-3c58-48be-b983-3c1f6b4f6d8f)

Finally, using `list_push_back` to append the **`ptr5`** data to the list:

![push_back](https://github.com/user-attachments/assets/ccfd6785-0655-4bf9-af53-344b69746d3d)
