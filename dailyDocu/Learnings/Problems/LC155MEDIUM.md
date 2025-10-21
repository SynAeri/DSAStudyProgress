---
id: LC155MEDIUM
aliases: []
tags: []
---


# Problem 
## 155 Min Stack

Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.

Implement the MinStack class:

    MinStack() initializes the stack object.
    void push(int val) pushes the element val onto the stack.
    void pop() removes the element on the top of the stack.
    int top() gets the top element of the stack.
    int getMin() retrieves the minimum element in the stack.

You must implement a solution with O(1) time complexity for each function.

## Explanation

This is a really good example of a diy system standard for Leetcode ( will update later )
it asks you to create different functions of a stack system where you use append and pop which seems
relatively simple, the hurdle lies in the getMin, where it is underlyingly an O(n) if treated like the rest,
this can ultimately go to a $O(n^2)$ worst case scenario since most of the methods are O(1) Ideally the goal is to achieve something akin to that Complexity

```python class MinStack:
    # First thought, use two stacks, where one stack correlates normal structure and the other correlates to the minimum, the minimum will always be at the top of the stack

    def __init__(self):
        # First initialise two stacks
        self.stack = []
        self.min_stack = []
        

    def push(self, val: int) -> None:
        # when a push is made we add to the stack
        self.stack.append(val)

        #If the value is less than or equal to the top of the stack or stack is empty then we append to min_stack
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)

    def pop(self) -> None:
        # When a value is popped, we remove it from the stack
        popped = self.stack.pop() # We keep the output of what is popped

        if popped == self.min_stack[-1]: # If the popped value is the smallest on the top then we remove it
            self.min_stack.pop()

        # if its a min
        

    def top(self) -> int:
        # return the top of the stack
        return self.stack[-1]
        

    def getMin(self) -> int:
        # Return the top of min_stack
        return self.min_stack[-1]
```

- [~] We spread out the operation of *getMin* throughout all operations, creating a new second stack to track the min_stack
    - [~] We do this when pushing, it adds to the min_stack when it is smaller than the top (where the top of stack is the smallest) and when the stack exists
    - [~] we ppop the min_stack when the popped value is also equal to the value at the top of the min_stck

