# Trees

## What is it?

Hierarchical data structure - nodes connected in a tree shape. Binary trees have at most 2 children per node. Trees are like linked lists with multiple "next" pointers.

**Think of it like:** A family tree or company org chart - parent nodes have child nodes.

## When to use it

- Hierarchical relationships
- Searching in sorted trees (BST)
- Path problems
- Tree modification (invert, flatten)

## The Pattern

**Traversal methods:**
- **DFS (Depth-First)**: Go deep before going wide
- **BFS (Breadth-First)**: Level by level

## Brute Force First

**Problem:** Maximum depth of binary tree

**Recursive approach:**
```python
def max_depth(root):
    if not root:
        return 0
    
    left_depth = max_depth(root.left)
    right_depth = max_depth(root.right)
    
    return 1 + max(left_depth, right_depth)
```
**Time:** O(n) - visit each node once  
**Space:** O(h) - height of tree (recursion stack)

## Optimized Solution

**Iterative BFS:**
```python
from collections import deque

def max_depth(root):
    if not root:
        return 0
    
    queue = deque([root])
    depth = 0
    
    while queue:
        depth += 1
        for _ in range(len(queue)):
            node = queue.popleft()
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
    
    return depth
```
**Time:** O(n)  
**Space:** O(n) - queue size

**Key insight:** Recursive is often simpler for trees. Use iterative when you need level-order processing.

## Code Template

**DFS (recursive):**
```python
def dfs(root):
    if not root:
        return
    
    # Pre-order: process root here
    dfs(root.left)
    # In-order: process root here (BST gives sorted order)
    dfs(root.right)
    # Post-order: process root here
```

**BFS (iterative):**
```python
from collections import deque

queue = deque([root])
while queue:
    node = queue.popleft()
    # Process node
    if node.left:
        queue.append(node.left)
    if node.right:
        queue.append(node.right)
```

## Common Mistakes

❌ **Forgetting null checks**
```python
if not root:
    return
```

❌ **Not handling leaf nodes correctly**
- Leaf: `not root.left and not root.right`

## Practice Problems

- [Maximum Depth](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
- [Validate BST](https://leetcode.com/problems/validate-binary-search-tree/)
- [Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)
- [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)
