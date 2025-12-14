# Math & Geometry

## What is it?

Problems that require recognizing mathematical patterns, applying formulas, or thinking about spatial relationships.

**Think of it like:** Applying high school math to solve puzzles efficiently.

## When to use it

- Number theory problems
- Geometric calculations
- Pattern recognition
- Optimization using math

## The Pattern

**Look for patterns:**
- Number sequences
- Geometric formulas
- Mathematical properties
- Optimization techniques

## Brute Force First

**Problem:** Reverse integer

**Brute force:**
```python
def reverse(x):
    sign = 1 if x >= 0 else -1
    x = abs(x)
    reversed_str = str(x)[::-1]
    return sign * int(reversed_str)
```
**Time:** O(log n) - number of digits  
**Space:** O(log n)

## Optimized Solution

**Mathematical approach:**
```python
def reverse(x):
    result = 0
    sign = 1 if x >= 0 else -1
    x = abs(x)
    
    while x:
        result = result * 10 + x % 10
        x //= 10
    
    result *= sign
    # Check overflow
    if result < -2**31 or result > 2**31 - 1:
        return 0
    return result
```
**Time:** O(log n)  
**Space:** O(1) - no string conversion

**Key insight:** Build reversed number digit by digit using modulo and division.

## Code Template

**GCD (Euclidean):**
```python
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a
```

**Prime check:**
```python
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True
```

## Common Mistakes

❌ **Integer overflow**
- Check bounds, especially for 32-bit integers

❌ **Floating point precision errors**
- Use integers when possible

## Practice Problems

- [Reverse Integer](https://leetcode.com/problems/reverse-integer/)
- [Happy Number](https://leetcode.com/problems/happy-number/)
- [Pow(x, n)](https://leetcode.com/problems/powx-n/)
- [Rectangle Overlap](https://leetcode.com/problems/rectangle-overlap/)
