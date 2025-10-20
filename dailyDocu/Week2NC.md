---
id: Week1NC
aliases: []
tags: []
---

# Neetcode Step 1 isPalindrome [EASY] Completed
>[!INFO TIMING: 30 minutes]

## My solution

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:

        # Iterates for s checks if the character is alphanumeric and if so joins it
        cleaned = ''.join(char.lower() for char in s if char.isalnum())
        # Now reverse and compare
        return cleaned == cleaned[::-1] ```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(n^2)$
- $O(n) * (O(n) O(n)) = O(n^2)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(1)$ (DISREGARDING MODIFICATION)


## Preferred Solution (Two-Pointers) {EASY}

### Sol(1) 
- [~] [[HashSets|Hash Set]]

#### More convoluted
```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        # Two pointers: start & end
        l, r = 0, len(s) - 1 # start left at 0, right at length of list -1 (elements starting at 0)

        # Goal: While 'while' stops at end length of 'r' decrements, and 'l' increments meeting at same number eventually
        while l < r: # while l (0) not larger than 'r' at max len(s)-1
            
            # reason why 'not' alphanum: so 'x' side moves if has '!' to match with characte accordingly
            while l < r and not self.alphaNum(s[l]): # while l is smaller and not alphanumeric move up left side
                l += 1 if
            while r > l and not self.alphaNum(s[r]): # if r is larger and not alphanumeric move down
                r -= 1
            if s[l].lower() != s[r].lower():
                return False
            l, r = l + 1, r - 1
        return True

    # Ord converts chars to ASCII Number code: ord('A') <= ord(c) <= ord('Z') || 65 <= c <= 90
    def alphaNum(self, c):
        return (ord('A') <= ord(c) <= ord('Z') or
                ord('a') <= ord(c) <= ord('z') or
                ord('0') <= ord(c) <= ord('9'))
```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(n)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(1)$ 

---
---

# Neetcode Step 2 TopKFrequent [MEDIUM] Completed
>[!INFO TIMING: 20 minutes]

## My solution
```python
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        # find the most frequent elements featured in array
        # current thinking: make a hash map and count the number of elements present
        # eg. {1: 2, 3: 4, 2: 3}
        # depending on k we return an appended list making O(n) due to creating a new list

        mostFrequent_hMap = {}
        MostFrequent = []

        for i in nums:
            mostFrequent_hMap[i] = mostFrequent_hMap.get(i, 0) + 1 # feature any repetitions
        
        print(mostFrequent_hMap)

        # Inefficient Method: since this is my first run, i will use a library method
        # Goal: sort hMap/dict to highest element, get items from list via K
        print(f"Sorted: {sorted(mostFrequent_hMap.items(), key=lambda item: item[1])[::-1]}")
        nums = sorted(mostFrequent_hMap.items(), key=lambda item: item[1])[::-1]
        #print(nums[0][0])
        for i in range(k):
            print(f"Got these in order: {nums[i][0]}")
            MostFrequent.append(nums[i][0])
            #MostFrequent.append()
            

        # Better method at the top of my head
        # Keep the hmap, sort it and remove the elements sorted, via len(nums)-k
        return(MostFrequent)     
```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(nlogn)$
- Hashmap $O(n)$
- Sorting $O(nlogn)$
- getting k elements $O(n)$

- $O(n) + (O(nlogn) + O(n)) = O(nlogn)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$
- Hashmap $O(n)$
- Sorted List $O(n)$

## Preferred Solution (T) {MEDIUM}

### Sol(1) 
- [~] [[HashSets|Hash Set]]

#### More convoluted
```python
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        # Count frequencies
        freq_map = {}
        for num in nums: 
            freq_map[num] = freq_map.get(num, 0) + 1 # Get list of numbers and number of happenings
        
        # Create buckets where index = frequency
        # bucket[i] contains all numbers with frequency i
        buckets = [[] for _ in range(len(nums) + 1)] # Creates x lists of [] in range of (len(nums) + 1) where len(nums)+1 is max possible number of repetitions
        # Creates buckets = [[], [], [], []]
        
        for num, freq in freq_map.items():
            buckets[freq].append(num)
        
        # Collect top k frequent elements
        result = []
        # Start from highest frequency (end of buckets)
        for i in range(len(buckets) - 1, -1, -1): # range(start, end, in(x) increments)
            for num in buckets[i]:
                result.append(num)
                if len(result) == k:
                    return result
        
        return result```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(n)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$ 


# Neetcode Step 3 Encoding & Decoding [MEDIUM] Failed
>[!INFO TIMING: 40 minutes]

## My solution
```python
```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(nlogn)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$

## Preferred Solution (T) {MEDIUm}

### Sol(1) 
- [~] [[HashSets|Hash Set]]

#### More convoluted
```python
class Solution:

    def encode(self, strs: List[str]) -> str:
        res = ""
        for s in strs:
            res += str(len(s)) + "#" + s # Join words via length(s)#word eg. kitty,go,bang ==> 5#kitty2#go4#bang
        return res

    def decode(self, s: str) -> List[str]:
        res = [] 
        i = 0

        while i < len(s):
            j = i
            while s[j] != '#': # if j is not # then we move it an integer up
                # Reason: So i becomes the number in 'x#' while j becomes the hashtag '#'
                j += 1

            length = int(s[i:j]) # Length is the number i from 5#kitty ==> j is #, i is 5, length = 5 
            i = j + 1 # i becomes k since j is hash, hence a letter must be next 
            j = i + length # j becomes the character AFTER the word ends
            res.append(s[i:j]) # appends renewed i ==k to j which is the trailing number at the end
            i = j # i becomes the number to prepare for next cycle

        return res
```
### Time Complexity
> [!NOTE] Time Complexity for solution == $O(n)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$ 

---
---

# Neetcode Step 4 (day2) products except self [MEDIUM] FINISHED
>[!INFO TIMING: 30/ 15 minutes]

## My solution
```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        # get gross product of all items in list except for i, append to list
        # straightaway method, make a new list, append by getting product of all items from nums[:x:]

        origin_list = nums
        product_list = []
        product_total = 1

        # In the case that the max number is 0, assume it will amount to nothing
        if max(nums) == 0:
            return(nums)

        for i, v in enumerate(nums):
            before_n = nums[:i]
            after_n = nums[i+1:]
            print(f"before_n {before_n} after_n {after_n}")
            product_total = 1
            for i in before_n:
                product_total *= i
            
            for i in after_n:
                product_total *= i
            
            product_list.append(product_total)
            product_total = 0
            print(product_list)
        # a*b*c*d*e = total 
        # removing one == a*b*c*d=total/e
        # removing all a = total/b*c*d*e
        # Next potential attempt past 30 mins
        # keep current list, change each value to the values they were meant to be, 
        # change number via
        return(product_list)
```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(n^2)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$

## Preferred Solution (T) {MEDIUM}

### Sol(1) 
- [~] [[HashSets|Hash Set]]

#### More convoluted
```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        res = [1] * (len(nums)) # Res start with all ones [1] * len.. == [1,1,1,...]
        prefix = 1 # Running product from the lft
        for i in range(len(nums)):
            """ Product of everything to left of i """
            res[i] = prefix # res[i] == prefix
            prefix *= nums[i] # prefix gets multiplied to the corr num

            """
            Example:
            [3,4,5,6]
            starts i=0 ==> res[i] = 1 prefix *= 1*3 == 3
            res == [3,1,1,1]

            i=1 ==> res[i] = 3 prefix *= 3*4 == 12
            res == [1,3,1,1]
            """

        postfix = 1 # Running product from Right
        for i in range(len(nums) - 1, -1, -1):
            res[i] *= postfix
            postfix *= nums[i]
        return res
```
### Time Complexity
> [!NOTE] Time Complexity for solution == $O(n)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$ 


# Neetcode Step 5 (day2) Valid Sudoku [MEDIUM] FAILED
>[!INFO TIMING: 30 minutes]

## My solution
```python
```

## Preferred Solution (T) {MEDIUM}

### Sol(1) 
- [~] [[HashSets|Hash Set]]

#### More convoluted
```python
class Solution:
    def isValidSudoku(self, board: List[List[str]]) -> bool:
        cols = defaultdict(set)
        rows = defaultdict(set)
        squares = defaultdict(set)

        for r in range(9): # iterate through rows
            for c in range(9): # Iterate through columns
                if board[r][c] == ".": 
                    continue
                if ( board[r][c] in rows[r] # if element in row is in the rows default dic
                    # Goal: check repetitions
                    or board[r][c] in cols[c] # or element in cols dic
                    or board[r][c] in squares[(r // 3, c // 3)]): # or in squares dic
                    return False

                cols[c].add(board[r][c]) # add items relating to cols c (which would be a value) the element present
                # in the board from [r][c] so lets say an item from row 3 column 2. 
                rows[r].add(board[r][c])
                squares[(r // 3, c // 3)].add(board[r][c]) # // to round it down so elements 0 - 2 == 0 and onwards 
                # represents the sectors
                print(f"added cols {cols}, rows {rows}, squares {squares}")

        return True
```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(n)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$ 

---
---

# Neetcode Step 4 (day3) Longest Consecutive Sequence [MEDIUM] FINISHED
>[!INFO TIMING: 50 minutes]

## My solution
```python
class Solution:
    def longestConsecutive(self, nums: List[int]) -> int:
        # Goal: Find the longest consecutive sequence of elements formed
        # Consecutive: Numbers that are 1 greater than previous element
        # First thought, sort numbers using inbuilt sort and put it in a set removing duplicates
        # inbuilt sorting gives O(nlogn)

        print(sorted(list(set(nums))))
        sorted_set = sorted(list(set(nums)))
        if len(nums) > 0:
            counter = 0 # Counter set to one due to there always being on consecutive to start
        else:
            return(0)
        
        reserve_count = [] # List of counts which we compare is the max
        # Loop in range of sorted set checking if x number has a one number difference, increase counter
        # print(f"max length: {len(nums)}, first item in list {sorted_set[1-1]} minus {sorted_set[1]} , {sorted_set}")
        for i in range(1, len(sorted_set), 1):
            # If the difference is one then it is consecutive, add to counter
            print(f"checking: {i} max length: {len(nums)}")
            if abs(sorted_set[i-1] - sorted_set[i]) == 1:
                print(f"this produces 1: {sorted_set[i-1]} and {sorted_set[i]}")
                counter += 1
            else:
                reserve_count.append(counter)
                counter = 0
        reserve_count.append(counter)
        if len(reserve_count) > 0:
            counter = max(reserve_count)
        counter += 1 # due to there always being one consecutive number


        return(counter)
```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(nlogn)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$

## Preferred Solution (T) {MEDIUM}

### Sol(1) 
- [~] [[HashSets|Hash Set]]

#### More convoluted
```python
class Solution:
    def longestConsecutive(self, nums: List[int]) -> int:
        if not nums: # if empty produce 0 number of consecutives
            return 0
        
        num_set = set(nums) # make list of numbers a set to remove duplicates
        max_length = 0
        
        for num in num_set:
            # Only start counting from sequence beginnings
            if num - 1 not in num_set:  # This is a sequence start!
                # see if a consecutive number lower than current does not exist 
                current_num = num
                current_length = 1
                
                # Count consecutive numbers
                while current_num + 1 in num_set: # while current num is the smallest, and there exists a consecutive inc. curr num + curr_length
                    current_num += 1
                    current_length += 1
                
                max_length = max(max_length, current_length) # Compare current_length + max length, and always choose max length, ensuring max length always chosen
        
        return max_length
```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(n)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$ 


# Neetcode Step 5 (day2) Valid Sudoku [MEDIUM] FAILED
>[!INFO TIMING: 30 minutes]

## My solution
```python
```

## Preferred Solution (T) {MEDIUM}

### Sol(1) 
- [~] [[HashSets|Hash Set]]

#### More convoluted
```python
class Solution:
    def isValidSudoku(self, board: List[List[str]]) -> bool:
        cols = defaultdict(set)
        rows = defaultdict(set)
        squares = defaultdict(set)

        for r in range(9): # iterate through rows
            for c in range(9): # Iterate through columns
                if board[r][c] == ".": 
                    continue
                if ( board[r][c] in rows[r] # if element in row is in the rows default dic
                    # Goal: check repetitions
                    or board[r][c] in cols[c] # or element in cols dic
                    or board[r][c] in squares[(r // 3, c // 3)]): # or in squares dic
                    return False

                cols[c].add(board[r][c]) # add items relating to cols c (which would be a value) the element present
                # in the board from [r][c] so lets say an item from row 3 column 2. 
                rows[r].add(board[r][c])
                squares[(r // 3, c // 3)].add(board[r][c]) # // to round it down so elements 0 - 2 == 0 and onwards 
                # represents the sectors
                print(f"added cols {cols}, rows {rows}, squares {squares}")

        return True
```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(n)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$ 

---
---

# Neetcode Step 5 (day4) Longest Consecutive Sequence [EASY] FAILED
>[!INFO TIMING: 20 minutes]

## My solution
```python
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        # Like stocks, buy low sell high, each element represents a day
        # each value in element(day) represents a value
        # given an array and practically clairvoyance EX we cannot skip days so it has to be checked in sequence
        # simple comparison where each iteration we compare if our pot. buy variable compares current with x day and change it
        # if it is larger then we sell at that time, 

        # potential edge case where [0] == max(prices) return 0
        if(prices[0] == max(prices)):
            return(0)

        buy_point = {0:prices[0] }
        sell_point = 0

        price_hmap = {}

        # Better, make a hashmap with day as item, and value relating to value of ith day
        for i,v in enumerate(prices):
            price_hmap[i] = price_hmap.get(i, v)
        print(price_hmap)

        # We can then find values which meet the reqs: i < i(of the largest value), v < v(largest i val)
        for i,v in enumerate(prices):
            # Check curr. value and assume a buy point
            # get best selling point

            # If v is larger than buy point and i is larger than 
            if v > buy_point and i > buy_point
            return(0)
        
```

### Time Complexity
> [!NOTE] Time Complexity for solution == $

### Space Complexity
> [!NOTE] Space Complexity for solution == 

## Preferred Solution (T) {EASY}

### Sol(1) 
- [~] [[HashSets|Hash Set]]

#### More convoluted
```python
price_hmap = {0: 7, 1: 1, 2: 5, 3: 3, 4: 6, 5: 4}

# Get a sorted list of the dictionary's keys
days = sorted(price_hmap.keys())

# We want to find a day `j` where the price is greater than a previous day `i`
max_profit = 0

# Loop through all possible buy days (i)
for i in range(len(days)):
    buy_day = days[i]
    buy_price = price_hmap[buy_day]

    # Loop through all possible sell days (j) after the buy day
    for j in range(i + 1, len(days)):
        sell_day = days[j]
        sell_price = price_hmap[sell_day]

        # Calculate the potential profit
        profit = sell_price - buy_price

        # Compare this profit with the max profit we've found so far
        if profit > max_profit:
            max_profit = profit

print(f"The maximum profit is: {max_profit}")
```

### Time Complexity
> [!NOTE] Time Complexity for solution == $O(n)$

### Space Complexity
> [!NOTE] Space Complexity for solution == $O(n)$ 

