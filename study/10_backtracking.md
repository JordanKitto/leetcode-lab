# Backtracking

## What is it?

Try all possibilities systematically. Build solutions incrementally, and if a path can't work, go back and try another.

**Think of it like:** Exploring a maze - try a path, if dead end, backtrack and try another.

## When to use it

- Generate all permutations/combinations
- Constraint satisfaction (N-Queens, Sudoku)
- Finding all paths/solutions
- "Try all possibilities" problems

## The Pattern

```python
def backtrack(path, choices):
    # Base case: solution found
    if is_solution(path):
        result.append(path.copy())
        return
    
    # Try each choice
    for choice in choices:
        if is_valid(choice, path):
            path.append(choice)      # Make choice
            backtrack(path, choices) # Recurse
            path.pop()               # Undo (backtrack)
```

## Brute Force First

**Problem:** Generate all permutations

**Recursive approach:**
```python
def permute(nums):
    if len(nums) == 1:
        return [nums]
    
    result = []
    for i in range(len(nums)):
        rest = nums[:i] + nums[i+1:]
        for perm in permute(rest):
            result.append([nums[i]] + perm)
    
    return result
```
**Time:** O(n! × n)  
**Space:** O(n!)

## Optimized Solution

**Backtracking:**
```python
def permute(nums):
    result = []
    
    def backtrack(path, remaining):
        if len(path) == len(nums):
            result.append(path.copy())
            return
        
        for i in range(len(remaining)):
            path.append(remaining[i])
            backtrack(path, remaining[:i] + remaining[i+1:])
            path.pop()  # Backtrack
    
    backtrack([], nums)
    return result
```
**Time:** O(n! × n)  
**Space:** O(n)

**Key insight:** Build solution step by step, undo when you backtrack.

## Code Template

```python
def backtrack(path, choices):
    if is_complete(path):
        result.append(path.copy())  # Must copy!
        return
    
    for choice in choices:
        if is_valid(choice):
            path.append(choice)
            backtrack(path, get_next_choices())
            path.pop()  # Undo
```

## Common Mistakes

❌ **Not copying path before adding to result**
```python
result.append(path)  # Wrong! Reference, not copy
result.append(path.copy())  # Correct
```

❌ **Forgetting to undo moves**
- Always restore state after recursion

## Practice Problems

- [Permutations](https://leetcode.com/problems/permutations/)
- [N-Queens](https://leetcode.com/problems/n-queens/)
- [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/)
- [Subsets](https://leetcode.com/problems/subsets/)
