# Stack

## What is it?

Last In, First Out (LIFO) - like a stack of plates. You can only add or remove from the top.

**Think of it like:** An undo button - the last action is the first one you undo.

## When to use it

Look for these clues:
- ✅ Matching pairs (parentheses, brackets)
- ✅ Nested structures
- ✅ "Next greater element"
- ✅ Reversing order
- ✅ Expression evaluation

## The Pattern

```python
stack = []

# Push
stack.append(item)

# Pop
item = stack.pop()

# Peek (look without removing)
top = stack[-1]

# Check if empty
if not stack:
    # Empty
```

## Brute Force First

**Problem:** Valid parentheses - check if all brackets match

**Brute force (recursive):**
```python
def is_valid(s):
    # Remove matching pairs repeatedly
    while '()' in s or '[]' in s or '{}' in s:
        s = s.replace('()', '').replace('[]', '').replace('{}', '')
    return s == ''
```
**Time:** O(n²) - multiple passes  
**Space:** O(n)

## Optimized Solution

**Stack approach:**
```python
def is_valid(s):
    stack = []
    mapping = {')': '(', '}': '{', ']': '['}
    
    for char in s:
        if char in mapping:  # Closing bracket
            if not stack or stack.pop() != mapping[char]:
                return False
        else:  # Opening bracket
            stack.append(char)
    
    return len(stack) == 0
```
**Time:** O(n) - one pass  
**Space:** O(n)

**Key insight:** When you see a closing bracket, check if it matches the most recent opening bracket (top of stack).

## Code Template

```python
def solve_with_stack(s):
    stack = []
    
    for char in s:
        if is_opening(char):
            stack.append(char)
        elif is_closing(char):
            if not stack or not matches(stack.pop(), char):
                return False
    
    return len(stack) == 0
```

## Common Mistakes

❌ **Not checking if stack is empty before popping**
```python
if not stack or stack.pop() != expected:
    return False
```

❌ **Forgetting to return `len(stack) == 0`**
- Stack should be empty if all matched

## Practice Problems

- [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) - Classic stack
- [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) - Next greater element
- [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) - Advanced
- [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) - Expression evaluation
