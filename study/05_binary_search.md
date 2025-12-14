# Binary Search

## What is it?

Instead of checking every element (linear search), binary search repeatedly cuts the search space in half. Like guessing a number between 1-100: "Is it 50?" → "Higher" → "Is it 75?" → "Lower"...

**Think of it like:** Finding a word in a dictionary - you don't start at page 1, you open to the middle and go left or right.

## When to use it

Look for these clues:
- ✅ Sorted array (or search space is monotonic)
- ✅ "Find target" in sorted data
- ✅ "Find first/last occurrence"
- ✅ Need O(log n) instead of O(n)
- ✅ Optimization problems with search space

## The Pattern

**Standard Binary Search:**
```python
left, right = 0, len(nums) - 1

while left <= right:
    mid = (left + right) // 2
    
    if nums[mid] == target:
        return mid
    elif nums[mid] < target:
        left = mid + 1  # Search right half
    else:
        right = mid - 1  # Search left half

return -1  # Not found
```

## Brute Force First

**Problem:** Find target in sorted array

**Brute force:**
```python
def search(nums, target):
    # Check every element
    for i in range(len(nums)):
        if nums[i] == target:
            return i
    return -1
```
**Time:** O(n)  
**Space:** O(1)

## Optimized Solution

**Binary search:**
```python
def search(nums, target):
    left, right = 0, len(nums) - 1
    
    while left <= right:
        mid = (left + right) // 2
        
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1  # Target in right half
        else:
            right = mid - 1  # Target in left half
    
    return -1
```
**Time:** O(log n) - cuts space in half each time  
**Space:** O(1)

**Key insight:** Since array is sorted, comparing middle element tells you which half to search.

## Code Template

```python
def binary_search(nums, target):
    left, right = 0, len(nums) - 1
    
    while left <= right:
        mid = (left + right) // 2
        
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1
```

**Finding first occurrence:**
```python
def find_first(nums, target):
    left, right = 0, len(nums) - 1
    result = -1
    
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            result = mid
            right = mid - 1  # Keep searching left
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return result
```

## Common Mistakes

❌ **Infinite loop with `left = mid` instead of `left = mid + 1`**
- Always move at least one step: `left = mid + 1` or `right = mid - 1`

❌ **Integer overflow** (rare in Python, but good practice)
```python
mid = left + (right - left) // 2  # Safer than (left + right) // 2
```

❌ **Forgetting array must be sorted**
- Binary search only works on sorted data!

❌ **Wrong condition: `left < right` vs `left <= right`**
- `left <= right`: includes the case where they meet
- `left < right`: stops before they meet (use when finding boundaries)

## Practice Problems

- [Binary Search](https://leetcode.com/problems/binary-search/) - Basic template
- [Search Insert Position](https://leetcode.com/problems/search-insert-position/) - Find insertion point
- [Find First and Last Position](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) - Boundary search
- [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) - Advanced variation
