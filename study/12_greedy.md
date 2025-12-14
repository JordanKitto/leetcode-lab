# Greedy

## What is it?

Make the best local choice at each step, hoping it leads to global optimum. Always choose what looks best right now.

**Think of it like:** Always taking the biggest cookie - works if bigger = better overall.

## When to use it

- Optimization problems
- When you can prove greedy choice is optimal
- Activity selection
- Scheduling problems

## The Pattern

**Step 1:** Sort by some criterion (key insight!)
**Step 2:** Process items in order, making greedy choice

## Brute Force First

**Problem:** Maximum activities you can do

**Brute force:**
```python
def max_activities(intervals):
    # Try all combinations
    max_count = 0
    for combo in all_combinations(intervals):
        if no_overlaps(combo):
            max_count = max(max_count, len(combo))
    return max_count
```
**Time:** O(2^n) - exponential!  
**Space:** O(n)

## Optimized Solution

**Greedy: Always pick activity that ends earliest**
```python
def max_activities(intervals):
    intervals.sort(key=lambda x: x[1])  # Sort by end time
    
    count = 1
    last_end = intervals[0][1]
    
    for start, end in intervals[1:]:
        if start >= last_end:  # No overlap
            count += 1
            last_end = end
    
    return count
```
**Time:** O(n log n) - sorting  
**Space:** O(1)

**Key insight:** Finishing early leaves more time for other activities!

## Code Template

```python
def greedy_solution(items):
    items.sort(key=lambda x: x.criterion)  # Sort is key!
    
    result = []
    for item in items:
        if is_valid(item, result):
            result.append(item)
    
    return result
```

## Common Mistakes

❌ **Not sorting correctly**
- Sorting is usually the key insight!

❌ **Using greedy when it doesn't work**
- Need to prove greedy choice leads to optimal solution

## Practice Problems

- [Activity Selection](https://leetcode.com/problems/non-overlapping-intervals/) - Similar concept
- [Jump Game](https://leetcode.com/problems/jump-game/)
- [Assign Cookies](https://leetcode.com/problems/assign-cookies/)
