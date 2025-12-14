# Intervals

## What is it?

Problems dealing with ranges - meeting times, date ranges, segments. Key operations: check overlap, merge intervals, find gaps.

**Think of it like:** Managing a calendar - events can overlap, need to merge, or find free time.

## When to use it

- Scheduling problems
- Merging overlapping ranges
- Finding conflicts or gaps
- Time-based problems

## The Pattern

**Always sort first!**
```python
intervals.sort(key=lambda x: x[0])  # Sort by start time
```

## Brute Force First

**Problem:** Merge overlapping intervals

**Brute force:**
```python
def merge(intervals):
    # Check every pair for overlap
    merged = []
    used = set()
    
    for i in range(len(intervals)):
        if i in used:
            continue
        current = intervals[i]
        for j in range(i+1, len(intervals)):
            if overlaps(current, intervals[j]):
                current = merge_two(current, intervals[j])
                used.add(j)
        merged.append(current)
    
    return merged
```
**Time:** O(n²)  
**Space:** O(n)

## Optimized Solution

**Sort and merge:**
```python
def merge(intervals):
    if not intervals:
        return []
    
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    
    for current in intervals[1:]:
        last = merged[-1]
        if current[0] <= last[1]:  # Overlaps
            last[1] = max(last[1], current[1])  # Merge
        else:
            merged.append(current)
    
    return merged
```
**Time:** O(n log n) - sorting  
**Space:** O(n)

**Key insight:** After sorting, you only need to check if current overlaps with the last merged interval.

## Code Template

```python
def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    
    for current in intervals[1:]:
        last = merged[-1]
        if current[0] <= last[1]:  # Overlap
            last[1] = max(last[1], current[1])
        else:
            merged.append(current)
    
    return merged
```

## Common Mistakes

❌ **Not sorting first**
- Critical step! Without sorting, can't merge efficiently

❌ **Off-by-one in overlap check**
```python
# Overlap if: a.start < b.end AND a.end > b.start
if a[0] < b[1] and a[1] > b[0]:
    # Overlap
```

## Practice Problems

- [Merge Intervals](https://leetcode.com/problems/merge-intervals/)
- [Meeting Rooms](https://leetcode.com/problems/meeting-rooms/)
- [Insert Interval](https://leetcode.com/problems/insert-interval/)
- [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/)
