---
id: LinkedLists
aliases: []
tags: []
---

# Linked Lists
- LinkedLists are made up of ListNodes
- They usually make up LinkedLists by connecting two Next nodes together

> [!INFO] Initialisation of LinkedLists
```python

class ListNode:
    def __init__(self, val):
        self.val = val
        self.next = None
        self.prev = None # If initialising a doubly linked list

dummy = ListNode()
tail = dummy # Use this to connect between List Nodes

tail.next = ListNode(val=2) # We make the next Listnode val to ListNode(val=2) 
tail = tail.next # Advance the tail to the ListNode of value 2
# So on and so forth
```

# Doubly Linked List,
- Like Linked Lists but can connect to previous Linked Lists
- Usually a head of the Linked List has no prev,
- Usually a tail of a linked list has no next

> [!INFO] Removing a List Node
- Make the prev just null or next null
```python
ListNode2 = tail.prev
ListNode2.next = null
tail = ListNode2
```
