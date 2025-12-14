# Sliding Window

## What is it?

Maintain a "window" (subarray/substring) that slides through the array. Expand the window by moving the right boundary, shrink it by moving the left boundary.

**Think of it like:** A camera zooming in and out - you can widen or narrow the view.

## When to use it

Look for these clues:
- ✅ "Subarray" or "substring" problems
- ✅ "Longest" or "shortest" subarray with property
- ✅ "At most K" or "exactly K" constraints
- ✅ Need to avoid O(n²) nested loops

## The Pattern

**Fixed Size Window:**
```python
# Window of size k
for i in range(len(nums) - k + 1):
    window = nums[i:i+k]
    # Process window
```

**Variable Size Window:**
```python
left = 0
for right in range(len(nums)):
    # Expand window
    while condition:
        # Shrink window
        left += 1
```

## Brute Force First

**Problem:** Maximum sum of subarray of size k

**Brute force:**
```python
def max_sum_subarray(nums, k):
    max_sum = float('-inf')
    
    # Check every possible subarray
    for i in range(len(nums) - k + 1):
        current_sum = sum(nums[i:i+k])
        max_sum = max(max_sum, current_sum)
    
    return max_sum
```
**Time:** O(n × k) - recalculating sum each time  
**Space:** O(1)

## Optimized Solution

**Sliding window (reuse previous sum):**
```python
def max_sum_subarray(nums, k):
    # Calculate sum of first window
    window_sum = sum(nums[:k])
    max_sum = window_sum
    
    # Slide window
    for i in range(k, len(nums)):
        # Remove leftmost, add rightmost
        window_sum = window_sum - nums[i-k] + nums[i]
        max_sum = max(max_sum, window_sum)
    
    return max_sum
```
**Time:** O(n) - one pass  
**Space:** O(1)

**Key insight:** Instead of recalculating the sum, subtract the element leaving and add the element entering.

## Code Template

**Variable size window:**
```python
def sliding_window(nums):
    left = 0
    result = 0
    
    for right in range(len(nums)):
        # Expand window
        # Add nums[right] to window
        
        # Shrink window if needed
        while condition_not_met:
            # Remove nums[left] from window
            left += 1
        
        # Update result
        result = max(result, right - left + 1)
    
    return result
```

## Common Mistakes

❌ **Not initializing first window correctly**
- Calculate the first window before the loop

❌ **Off-by-one in window size**
- Window size = `right - left + 1`

❌ **Shrinking window too much or too little**
- Make sure condition in `while` loop is correct

## Practice Problems

- [Maximum Average Subarray](https://leetcode.com/problems/maximum-average-subarray-i/) - Fixed window
- [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) - Variable window
- [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) - Advanced
- [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) - With hash map
