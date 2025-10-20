---
id: Week1NC
aliases: []
tags: []
---

# LeetCode Progress - Week 1

## Problem 1: Contains Duplicate (Easy) ✅
**Time:** ~15 minutes | **Status:** Completed

### Problem Summary
Check if array contains any duplicates.

### My Solution
```python
class Solution:
    def hasDuplicate(self, nums: List[int]) -> bool:
        comparedVal = 0
        for i in range(len(nums)):
            comparedVal = nums[0]
            nums.pop(0)
            if comparedVal in nums: 
                return True
        return False
```

**Complexity:** Time O(n²), Space O(1)
- Outer loop: O(n)
- pop(0): O(n) (shifts elements)
- `in` operator: O(n)

**Issues:** Modifies input array (generally avoid unless specified)

### Optimal Solution - Hash Set
```python
def hasDuplicate(self, nums: List[int]) -> bool:
    return len(nums) != len(set(nums))
```

**Complexity:** Time O(n), Space O(n)

### Key Takeaways
- Hash sets provide O(1) lookup time
- Avoid modifying input unless explicitly allowed
- Built-in functions are often acceptable and preferred

---

## Problem 2: Valid Anagram (Easy) ✅
**Time:** ~8 minutes | **Status:** Completed

### Problem Summary
Determine if two strings are anagrams of each other.

### My Solution
```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        return sorted(list(s)) == sorted(list(t))
```

**Complexity:** Time O(n log n), Space O(n)
- Sorting dominates time complexity

### Optimal Solutions

#### Approach 1: Hash Map (Manual)
```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        anagram_hmap = {}
        
        for i in s:
            anagram_hmap[i] = anagram_hmap.get(i, 0) + 1 # add to the value of key to dictate occur.

        for i in t:
            if i not in anagram_hmap:
                return(False)
            anagram_hmap[i] -= 1 
            if anagram_hmap[i] < 0: # there exists more character from compared
                return(False)

        # Final check see if all anagram values are 0
        for i in anagram_hmap.values():
            if i != 0:
                return(False)
        
        return(True) # Matches so is anagram
        
```

#### Approach 2: Counter (Clean)
```python
from collections import Counter
def isAnagram(self, s: str, t: str) -> bool:
    return Counter(s) == Counter(t)
```

**Complexity:** Time O(n), Space O(1) - limited by alphabet size

### Key Takeaways
- Built-in algorithms are recommended when available
- Early exit optimizations can improve average case
- Counter is perfect for frequency comparisons

---

## Problem 3: Two Sum (Easy) ✅
**Time:** ~25 minutes | **Status:** Completed

### Problem Summary
Find two numbers in array that add up to target, return their indices.

### My Solution
```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        comparedVal = {}
        for i in range(len(nums)):
            comparedVal[nums[i]] = i  # Issue: overwrites duplicate values
        
        for i in comparedVal:
            if (target-i) in comparedVal:
                return [comparedVal.get(i), comparedVal.get(target-i)]
        return nums
```

**Issues:** 
- Overwrites duplicate values in hash map
- Two-pass approach is inefficient

### Optimal Solution - One Pass Hash Map
```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        seen = {}
        
        for i, num in enumerate(nums):
            complement = target - num
            if complement in seen:
                return [seen[complement], i]
            seen[num] = i
```

**Complexity:** Time O(n), Space O(n)

### Key Takeaways
- `enumerate()` provides clean index access
- One-pass solution avoids duplicate value issues
- Store values as you iterate, check for complement

---

## Problem 4: Group Anagrams (Medium) ❌
**Time:** ~40 minutes | **Status:** Failed

### Problem Summary
Group strings that are anagrams of each other.

### My Approach (Failed)
```python
# Attempted to sort by length first, then group
# Logic was flawed - length alone doesn't determine anagrams
strs = sorted(strs, key=len)
# ... complex logic that didn't work
```

**Issues:**
- Focused on length instead of character composition
- Overcomplicated the grouping logic

### Correct Solution - Sorted String as Key
```python
class Solution:
    def groupAnagrams(self, strs: List[str]) -> List[List[str]]:
        anagram_map = {}
        
        for word in strs:
            # Use sorted string as key
            key = ''.join(sorted(word))
            
            if key in anagram_map:
                anagram_map[key].append(word)
            else:
                anagram_map[key] = [word]
        
        return list(anagram_map.values())
```

**Complexity:** Time O(n × k log k), Space O(n × k)
- n = number of strings, k = max string length

### Alternative - Character Count as Key
```python
from collections import defaultdict

class Solution:
    def groupAnagrams(self, strs: List[str]) -> List[List[str]]:
        anagram_map = defaultdict(list)
        
        for word in strs:
            # Create count array for a-z
            count = [0] * 26
            for char in word:
                count[ord(char) - ord('a')] += 1
            
            # Use tuple of counts as key
            anagram_map[tuple(count)].append(word)
        
        return list(anagram_map.values())
```

### Key Takeaways
- Anagrams have identical sorted character sequences
- Hash maps with meaningful keys solve grouping problems
- Character frequency can serve as a unique identifier
- Don't overcomplicate - start with the simplest approach

---

## Weekly Summary
**Completed:** 3/4 problems  
**Success Rate:** 75%

### Strengths
- Good time complexity analysis
- Understanding of hash map applications
- Clean code structure

### Areas for Improvement
- Avoid overcomplicating solutions
- Practice medium problems more
- Focus on the core problem requirements first

### Next Week Goals
- Complete all easy problems under 15 minutes
- Attempt 2 medium problems
- Practice string manipulation problems
