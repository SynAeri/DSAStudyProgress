---
id: Hashmap
aliases: []
tags: []
---

# Hash Map

> [!INFO] **(DICT)** Data Structure which stores key-value pairs with O(1) Lookup time
```python
# Intitialise Hashmap
hMap = {}
wList = ['headed']

for i in wlist[0]:
    hMap[i] = hMap.get(i, 0) + 1 # any repetitions that i shows, it will add onto an existing element in list, otherwise starts with 1
print(hMap) # {'h':1, 'e':2, 'a':1, 'd': 2}


```

# HASHMAP PATTERNS - O(1) lookup/insert
> [!NOTE] Use when:
- Track unique Elements (no dupes)
- Membership testing (if X in collection)
- **disregard** for counts or values
- Operations (differences intersections etc)

# 1. Frequency Counter
```python
freq = {}
for x in items:
    freq[x] = freq.get(x, 0) + 1```

# 2. Two Sum Pattern  
```python
seen = {}
for i, num in enumerate(nums):
    if target - num in seen:
        return [seen[target - num], i]
    seen[num] = i```

# 3. Anagram/Frequency Match
```python
return Counter(s) == Counter(t)```

# SET PATTERNS - O(1) membership test

# 1. Duplicate Detection
```seen = set()
if x in seen: # duplicate!```

# 2. Unique Elements
```python
unique = set(array)```

# WHEN TO USE:
# HashMap: Need counts, mappings, or key→value
# Set: Just need unique, existence, or membership
# Both: O(1) average for add/remove/lookup

