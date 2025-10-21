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
dummy = LinkedList()
tail = dummy # Use this to connect between List Nodes

tail.next = ListNode(val=2) # We make the next Listnode val to ListNode(val=2) 
tail = tail.next # Advance the tail to the ListNode of value 2
# So on and so forth
```
