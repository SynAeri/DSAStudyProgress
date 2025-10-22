---
id: LC155MEDIUM
aliases: []
tags: []
---


# Problem 
## 707 Design Linked List

Design your implementation of the linked list. You can choose to use a singly or doubly linked list.
A node in a singly linked list should have two attributes: val and next. val is the value of the current node, and next is a pointer/reference to the next node.
If you want to use the doubly linked list, you will need one more attribute prev to indicate the previous node in the linked list. Assume all nodes in the linked list are 0-indexed.

Implement the MyLinkedList class:

    MyLinkedList() Initializes the MyLinkedList object.
    int get(int index) Get the value of the indexth node in the linked list. If the index is invalid, return -1.
    void addAtHead(int val) Add a node of value val before the first element of the linked list. After the insertion, the new node will be the first node of the linked list.
    void addAtTail(int val) Append a node of value val as the last element of the linked list.
    void addAtIndex(int index, int val) Add a node of value val before the indexth node in the linked list. If index equals the length of the linked list, the node will be appended to the end of the linked list. If index is greater than the length, the node will not be inserted.
    void deleteAtIndex(int index) Delete the indexth node in the linked list, if the index is valid

## Explanation

This is a really difficult and wordy problem that requires you to read in detail the problem and solve it strictly and accordingly

```python
# Initialises a ListNode
class ListNode:
    def __init__(self, val):
        # Purpose of this: initiate a ListNode to add to the LinkedList with an empty Next which exists
        # We use this in addAtIndex to trivialise the making of the ListNode,
        self.val = val
        self.next = None

class MyLinkedList(object):

    def __init__(self):
        # You can typically initialise a ListNode by doing ListNode()

        self.head = None # Initialises linked list
        self.size = 0 # Starts with base size of Linked List zero
        

    def get(self, index: int) -> int:

        # Edge case, if the index is less than 0 or the index is greater than the size of the LinkedList we return -1
        # -1 == invalid

        # If the head is, for instance, still none, the size will be none
        # if we ran it without this consideration we would get an error message
        if index < 0 or index >= self.size:
            return -1
       
        # We initialise an equivalent of a tail to traverse the LinkedList
        current = self.head

        # 
        for i in range(0, index):
            current = current.next
        
        return current.val
        

    def addAtHead(self, val: int) -> None:
        # This calls the addatindex instead of making one here
        self.addAtIndex(0,val)
        

    def addAtTail(self, val: int) -> None:
        # This calls the add at index to add it at index.length and val
        self.addAtIndex(self.size, val)
        


    def addAtIndex(self, index: int, val: int) -> None:
        """
        Add a node of value val before the index-th node in the linked list. If index equals to the length of linked
        list, the node will be appended to the end of linked list. If index is greater than the length, the node will not
        be inserted.
        """
        if index > self.size:
            return

        current = self.head
        new_node = ListNode(val)

        if index <= 0:
            new_node.next = current
            self.head = new_node
        else:
            for _ in range(index - 1):
                current = current.next
            new_node.next = current.next
            current.next = new_node

        self.size += 1 # we add this to consider edge cases where the index is larger than the size, supplements the dynamic array length which linked lists cannot do

    def deleteAtIndex(self, index: int) -> None:
        # delete indexth node in linked list if its valid

        if index < 0 or index >= self.size: # We check if its out of bounds
            return
        
        current = self.head

        if index == 0: # means that we remove the head, making the head the next value instead
            self.head = self.head.next
        else:
            for i in range(0, index-1):
                current = current.next # we move until we found the element behind the indexth element
            current.next = current.next.next # we make the element behind the indexth element connect to the node after the indexth element

        self.size -= 1 # we add this to consider edge cases where the index is larger than the size, supplements the dynamic array length which linked lists cannot do

        
# Your MyLinkedList object will be instantiated and called as such:
# obj = MyLinkedList()
# param_1 = obj.get(index)
# obj.addAtHead(val)
# obj.addAtTail(val)
# obj.addAtIndex(index,val)
# obj.deleteAtIndex(index)
```
