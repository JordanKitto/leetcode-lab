# Bit Manipulation

## What is it?

Working with individual bits (0s and 1s) instead of whole numbers. Super efficient for set operations and certain problems.

**Think of it like:** A row of light switches - each bit is a switch you can flip.

## When to use it

- Set operations (subset, combination)
- Finding single/missing number
- Power of 2 checks
- Extreme efficiency needed

## The Pattern

```python
# Get bit at position i
bit = (num >> i) & 1

# Set bit to 1
num |= (1 << i)

# Set bit to 0
num &= ~(1 << i)

# Toggle bit
num ^= (1 << i)
```

## Brute Force First

**Problem:** Find single number (all appear twice except one)

**Brute force:**
```python
def single_number(nums):
    counts = {}
    for num in nums:
        counts[num] = counts.get(num, 0) + 1
    
    for num, count in counts.items():
        if count == 1:
            return num
```
**Time:** O(n)  
**Space:** O(n)

## Optimized Solution

**XOR trick:**
```python
def single_number(nums):
    result = 0
    for num in nums:
        result ^= num  # XOR cancels pairs
    return result
```
**Time:** O(n)  
**Space:** O(1) - no extra storage!

**Key insight:** 
- `a ^ a = 0` (number XOR itself = 0)
- `a ^ 0 = a` (number XOR 0 = number)
- Pairs cancel out, single number remains

## Code Template

```python
# Count set bits
def count_bits(n):
    count = 0
    while n:
        count += n & 1
        n >>= 1
    return count

# Power of 2 check
def is_power_of_two(n):
    return n > 0 and (n & (n - 1)) == 0
```

## Common Mistakes

❌ **Off-by-one in bit positions**
- Bits are 0-indexed from right

❌ **Not understanding XOR properties**
- `a ^ a = 0`, `a ^ 0 = a`

## Practice Problems

- [Single Number](https://leetcode.com/problems/single-number/)
- [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/)
- [Power of Two](https://leetcode.com/problems/power-of-two/)
- [Reverse Bits](https://leetcode.com/problems/reverse-bits/)
