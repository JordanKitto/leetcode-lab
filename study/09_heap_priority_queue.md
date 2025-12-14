# Heap / Priority Queue

## What is it?

Tree structure where parent is always smaller (min-heap) or larger (max-heap) than children. The smallest/largest element is always at the top.

**Think of it like:** A tournament bracket - the winner is always at the top.

## When to use it

- Find K largest/smallest elements
- Priority scheduling
- Merge K sorted lists
- "Top K" problems

## The Pattern

```python
import heapq

# Min-heap (default)
heap = []
heapq.heappush(heap, 5)
heapq.heappush(heap, 2)
top = heapq.heappop(heap)  # Returns 2 (smallest)

# Max-heap (negate values)
max_heap = []
heapq.heappush(max_heap, -5)
top = -heapq.heappop(max_heap)  # Returns 5
```

## Brute Force First

**Problem:** Find K largest elements

**Brute force:**
```python
def find_k_largest(nums, k):
    nums.sort(reverse=True)
    return nums[:k]
```
**Time:** O(n log n) - sorting  
**Space:** O(1)

## Optimized Solution

**Min-heap of size K:**
```python
import heapq

def find_k_largest(nums, k):
    heap = []
    
    for num in nums:
        heapq.heappush(heap, num)
        if len(heap) > k:
            heapq.heappop(heap)  # Remove smallest
    
    return heap
```
**Time:** O(n log k) - better than O(n log n) when k << n  
**Space:** O(k)

**Key insight:** Keep only K elements in heap. Smallest ones get removed, largest stay.

## Code Template

```python
import heapq

heap = []
for item in items:
    heapq.heappush(heap, item)
    if len(heap) > k:
        heapq.heappop(heap)  # Keep only k largest
```

## Common Mistakes

❌ **Forgetting Python's heapq is min-heap**
- Negate values for max-heap

❌ **Not maintaining heap size**
- For "top K", always pop when size > k

## Practice Problems

- [Kth Largest Element](https://leetcode.com/problems/kth-largest-element-in-an-array/)
- [Merge K Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)
- [Top K Frequent](https://leetcode.com/problems/top-k-frequent-elements/)
