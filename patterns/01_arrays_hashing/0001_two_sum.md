# Two Sum

**Problem:** [LeetCode 1 - Two Sum](https://leetcode.com/problems/two-sum/)  
**Pattern:** Arrays & Hashing  
**Difficulty:** Easy  
**Date Solved:** 2025-12-14

## Problem Statement

Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

**Example:**
```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: Because nums[0] + nums[1] == 9, we return [0, 1].
```

## Brute Force Approach

**My first solution:**
```python
def twoSum(nums, target):
    # Check every pair
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return []
```

**Time Complexity:** O(n²) - checking all pairs  
**Space Complexity:** O(1)

**Why it works:** Simple and straightforward - check every possible pair until we find the one that sums to target.

## Optimized Solution

**After reading the pattern guide:**
```python
def twoSum(nums, target):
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

**Time Complexity:** O(n) - single pass through array  
**Space Complexity:** O(n) - storing seen numbers

**Key insight:** Instead of checking all pairs (O(n²)), use a hash map to remember what we've seen. For each number, check if its complement (target - num) exists in the map. This transforms the problem from "check all pairs" to "lookup in hash map" (O(1) lookup).

## What I Learned

1. **Hash maps for O(1) lookups** - When you need to check if something exists, hash maps are much faster than linear search.

2. **Complement pattern** - For "find two numbers that sum to X", think: "if I have num, I need (X - num)". Store what you've seen, check for what you need.

3. **Check before adding** - Make sure to check if complement exists BEFORE adding current number to map, otherwise you might use the same element twice.

## Mistakes Made

- Initially tried to add to map first, then check - this caused issues with duplicate values
- Forgot to handle the case where no solution exists (though problem guarantees one exists)

## Pattern Recognition

**When I see this pattern:**
- "Find two numbers that..."
- "Check if complement exists..."
- Need O(1) lookups instead of O(n) searches

**I think:** Use a hash map to store seen values, check for complement as you iterate.

