---
id: LC3539HARD
aliases: []
tags: []
---

# Problem 
## 3539 - Find Sum of Array Product of Magical Sequences

You are given two integers, m and k, and an integer array nums.
A sequence of integers seq is called magical if:
- seq has a size of m.
- 0 <= `seq[i]` < nums.length
- The binary representation of $2^(seq[0]) + 2^(seq[1]) + ... + 2^(seq[m - 1]) has k set bits.$

The array product of this sequence is defined as prod(seq) = (nums[seq[0]] * nums[seq[1]] * ... * nums[seq[m - 1]]).

Return the sum of the array products for all valid magical sequences.

Since the answer may be large, return it modulo 109 + 7.

A set bit refers to a bit in the binary representation of a number that has a value of 1.

## Interpretation

| Variable | Problem Desc. Meaning | Role |
|--------|------------|------|
| M | Integer | Required length of sequence *seq* |
| k | Integer | target number of set bits (1s) in the binary sum S.|
| nums | Array of ints | Source array whose values contribute to final product|
| seq | Seq of ints | Sequence we are **constructing**, elements are **indices** into the nums array. Seq is not an input |
| N | implicitly nums.length | total num. of unique indices/powers of two available for selection|

A. SEQ. Constraints
"""
- seq has a size of m.
- 0 <= `seq[i]` < nums.length
- The binary representation of $2^(seq[0]) + 2^(seq[1]) + ... + 2^(seq[m - 1]) has k set bits.$
"""
- [~] Meaning: Choose exactly **m indices**, every **element** in seq must be **valid index** in nums array (i.e 0 to len(nums)-1)
- [~] Detail: Indices in seq can be repeated i.e if m == 3, + nums.length == 2, sequence can be $[0,0,0] or [1,1,1]$ 

B. Array product def
$Prod(seq) = (nums[seq[0]] * nums[seq[1]] * ... * nums[seq[m-1]])$


- [~] Meaning: Simple mult of values from nums array w/ elements of seq as indices, refer to **A**
- [~] Order Important: Seq = $[0,1]$ != Seq = $[1,0]$ 


C. Magical Condition
$ Binary Rep of S= 2^(seq[0]) + 2^(seq[1]) + ... + 2^(seq[m-1]) has k set bits$

- [~] The Sum (S): Sum S != k, S can be a potentially large number via addition of m powers of 2, and **recall m == required length of the sequence and exactly m indices, must be chosen for A**
    Example: $seq = [0,0,1], S = 2^0 + 2^0 + 2^1 = 1 + 1 + 2 = 4$ 
- [~] Set bit count (k) The binary rep of S must contain **exactly k** set bits (1s) 

---
# Solution Copied
We need to pick the exact m (total count) numbers from a list so that exactly k (target_odd) numbers are odd. Each number can be used multiple times
Solution explores all possibilities recursively, keeping track of which numbers are left to pick and how many odd numbers are still needed\
- Memoization speeds things up avoiding calculations
```python
# Imports necessary Modules and defines a large modulo constant which avoids int. overflow
MOD = 10**9 + 7
from functools import lru_cache
import math
from typing import List

class Solution:
    def magicalSum(self, m: int, k: int, nums: List[int]) -> int:
        
        # Define recursive helper dfs with memoization (lru_cache) to explore all comnbinations
        @lru_cache(None)

        # remaining: How many numbers still needed to pick
        # odd_needed: How many odd numbers needed to satisfy target
        # Index: Current numbers considering from list
        # Carry: Keeps track of binary carry when combining numbers
        def dfs(remaining, odd_needed, index, carry): 
            if remaining < 0 or odd_needed < 0 or remaining + carry.bit_count() < odd_needed:
                return 0
            if remaining == 0:
                return 1 if odd_needed == carry.bit_count() else 0
            if index >= len(nums):
                return 0
            
            ans = 0
            for take in range(remaining + 1):
                ways = math.comb(remaining, take) * pow(nums[index], take, MOD) % MOD
                new_carry = carry + take
                ans += ways * dfs(remaining - take, odd_needed - (new_carry % 2), index + 1, new_carry // 2)
                ans %= MOD
            return ans
        
        return dfs(m, k, 0, 0)
```
