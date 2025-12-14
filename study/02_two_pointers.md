# Two Pointers

## What is it?

Use two pointers moving through an array/string. They can move from opposite ends toward each other, or both move in the same direction at different speeds.

**Think of it like:** Two people walking toward each other, or one fast runner and one slow runner.

## When to use it

Look for these clues:
- ✅ Sorted array (or can be sorted)
- ✅ "Find pairs" or "Find triplets"
- ✅ Palindrome problems
- ✅ "Remove duplicates"
- ✅ Need to avoid O(n²) nested loops

## The Pattern

**Opposite Ends Pattern:**
```python
left = 0
right = len(nums) - 1

while left < right:
    if condition:
        left += 1
    else:
        right -= 1
```

**Same Direction (Fast/Slow):**
```python
slow = 0
for fast in range(len(nums)):
    if condition:
        nums[slow] = nums[fast]
        slow += 1
```

## Brute Force First

**Problem:** Find two numbers in sorted array that sum to target

**Brute force:**
```python
def two_sum_sorted(nums, target):
    # Check all pairs
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return []
```
**Time:** O(n²)  
**Space:** O(1)

## Optimized Solution

**Two pointers from opposite ends:**
```python
def two_sum_sorted(nums, target):
    left = 0
    right = len(nums) - 1
    
    while left < right:
        current_sum = nums[left] + nums[right]
        
        if current_sum == target:
            return [left, right]
        elif current_sum < target:
            left += 1  # Need bigger number
        else:
            right -= 1  # Need smaller number
    
    return []
```
**Time:** O(n) - one pass  
**Space:** O(1)

**Key insight:** Since array is sorted, if sum is too small, move left pointer right (bigger numbers). If too big, move right pointer left (smaller numbers).

## Code Template

**Opposite Ends:**
```python
left, right = 0, len(nums) - 1

while left < right:
    if nums[left] + nums[right] == target:
        return [left, right]
    elif nums[left] + nums[right] < target:
        left += 1
    else:
        right -= 1
```

**Fast/Slow (Remove Duplicates):**
```python
slow = 0
for fast in range(1, len(nums)):
    if nums[fast] != nums[slow]:
        slow += 1
        nums[slow] = nums[fast]
```

## Common Mistakes

❌ **Off-by-one with `left <= right` vs `left < right`**
- Use `left < right` when you want them to meet but not cross
- Use `left <= right` when you need to check the middle element

❌ **Moving wrong pointer**
- If sum too small → need bigger → move left pointer right
- If sum too big → need smaller → move right pointer left

❌ **Not handling empty/single element**
```python
if not nums or len(nums) < 2:
    return []
```

## Practice Problems

- [Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) - Classic opposite ends
- [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) - Character-by-character check
- [Remove Duplicates](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) - Fast/slow pattern
- [3Sum](https://leetcode.com/problems/3sum/) - Two pointers with third element
