---
id: arrays
aliases: []
tags: []
---

# Static Arrays
- You can only really shift values to add or replace a value to remove such values
- Static arrays cannot be added onto
- A good amount of programming languages to default to static arrays

```python # Remove value at index i before shifting elements to the left.
# Assuming i is a valid index.
def removeMiddle(arr, i, length):
    # Shift starting from i + 1 to end.
    for index in range(i + 1, length):
        arr[index - 1] = arr[index]
    # No need to 'remove' arr[i], since we already shifted
```

# Dynamic Arrayp
