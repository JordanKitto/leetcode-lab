# Arrays & Hashing

## What is it?

Hash maps (dictionaries) let you store and look up values instantly. Instead of checking every element (slow), you can ask "do I have this?" and get an answer immediately.

**Think of it like:** A phone book - you don't read every name, you jump straight to the letter you need.

## When to use it

Look for these clues in problems:
- ✅ "Find two numbers that..."
- ✅ "Count how many times..."
- ✅ "Check if something exists..."
- ✅ "Group similar items..."
- ✅ Need O(1) lookups instead of O(n) searches

## The Pattern

**Step 1:** Create a hash map to store what you've seen
```python
seen = {}  # or defaultdict(int) for counting
```

**Step 2:** As you go through the array, check the map
```python
for item in array:
    if what_you_need in seen:
        # Found it!
    seen[item] = value  # Remember this
```

## Brute Force First

**Problem:** Find two numbers that add up to target

**Brute force approach:**
```python
def two_sum(nums, target):
    # Check every pair - simple but slow
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return []
```
**Time:** O(n²) - checking all pairs  
**Space:** O(1) - no extra storage

## Optimized Solution

**Same problem, hash map approach:**
```python
def two_sum(nums, target):
    seen = {}  # number -> index
    
    for i, num in enumerate(nums):
        complement = target - num  # What number do we need?
        
        if complement in seen:
            # Found it! Return both indices
            return [seen[complement], i]
        
        # Remember this number and its index
        seen[num] = i
    
    return []
```
**Time:** O(n) - one pass through array  
**Space:** O(n) - storing seen numbers

**Key insight:** Instead of checking all pairs, remember what you've seen and check if the complement exists.

## Code Template

```python
def solve_with_hashmap(nums):
    seen = {}
    
    for i, num in enumerate(nums):
        # Check if what you need is already seen
        if needed_value in seen:
            return [seen[needed_value], i]
        
        # Store current value
        seen[num] = i
    
    return []
```

## Common Mistakes

❌ **Forgetting to check if key exists**
```python
if seen[key]:  # Wrong! KeyError if not found
if key in seen:  # Correct
```

❌ **Using same element twice**
```python
# In two sum, make sure you check BEFORE adding to map
if complement in seen:  # Check first
    return [seen[complement], i]
seen[num] = i  # Then add
```

❌ **Not handling empty/null inputs**
```python
if not nums:
    return []
```

## Practice Problems

- [Two Sum](https://leetcode.com/problems/two-sum/) - Classic hash map problem
- [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) - Simple existence check
- [Group Anagrams](https://leetcode.com/problems/group-anagrams/) - Grouping with hash map
- [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) - Set operations
