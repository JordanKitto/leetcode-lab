# Warmups

## What is it?

Basic programming problems that build your foundation. These teach you to think step-by-step, handle edge cases, and write clean code.

**Think of it like:** Learning to walk before you run. Master the basics before tackling complex algorithms.

## When to use it

- Starting your LeetCode journey
- Building confidence
- Learning basic operations (loops, conditionals)
- Understanding problem-solving thinking

## The Pattern

**Step 1:** Understand what the problem is asking
**Step 2:** Break it into smaller steps
**Step 3:** Handle edge cases (empty input, single element)
**Step 4:** Write clean, readable code

## Brute Force First

**Problem:** Reverse a string

**Simple approach:**
```python
def reverse_string(s):
    result = ""
    for i in range(len(s) - 1, -1, -1):
        result += s[i]
    return result
```
**Time:** O(n)  
**Space:** O(n)

## Optimized Solution

**Pythonic way:**
```python
def reverse_string(s):
    return s[::-1]  # Slice notation
```
**Time:** O(n)  
**Space:** O(n)

**Or in-place (if allowed):**
```python
def reverse_string(s):
    s = list(s)  # Convert to list (strings immutable)
    left, right = 0, len(s) - 1
    while left < right:
        s[left], s[right] = s[right], s[left]
        left += 1
        right -= 1
    return ''.join(s)
```

## Common Patterns

**Iterating through array:**
```python
for i in range(len(nums)):
    # Use nums[i]

for num in nums:
    # Use num directly

for i, num in enumerate(nums):
    # Use both index and value
```

**Finding min/max:**
```python
minimum = min(nums)
maximum = max(nums)

# Or manually
minimum = nums[0]
for num in nums:
    if num < minimum:
        minimum = num
```

## Common Mistakes

❌ **Not handling empty inputs**
```python
if not nums:
    return []
```

❌ **Off-by-one in loops**
- `range(n)` goes from 0 to n-1
- `range(len(nums))` gives valid indices

❌ **Forgetting edge cases**
- Empty array: `[]`
- Single element: `[1]`
- All same values: `[1, 1, 1]`

## Practice Problems

- [Reverse String](https://leetcode.com/problems/reverse-string/)
- [Valid Anagram](https://leetcode.com/problems/valid-anagram/)
- [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
- [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) - Kadane's algorithm intro
