# Graphs

## What is it?

Nodes connected by edges. Like a social network - people (nodes) connected by friendships (edges).

**Think of it like:** A map - cities (nodes) connected by roads (edges).

## When to use it

- Modeling relationships
- Finding paths
- Cycle detection
- Connected components

## The Pattern

**Two main traversals:**
- **DFS**: Go deep (like exploring one path fully)
- **BFS**: Level by level (like ripples in water)

## Brute Force First

**Problem:** Find if path exists from A to B

**Brute force (try all paths):**
```python
def has_path(graph, start, end):
    # Try every possible path
    # Very inefficient, exponential time
    pass
```

## Optimized Solution

**DFS:**
```python
def has_path(graph, start, end, visited=None):
    if visited is None:
        visited = set()
    
    if start == end:
        return True
    
    visited.add(start)
    
    for neighbor in graph[start]:
        if neighbor not in visited:
            if has_path(graph, neighbor, end, visited):
                return True
    
    return False
```

**BFS (for shortest path):**
```python
from collections import deque

def shortest_path(graph, start, end):
    queue = deque([(start, 0)])
    visited = {start}
    
    while queue:
        node, dist = queue.popleft()
        if node == end:
            return dist
        
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, dist + 1))
    
    return -1
```

## Code Template

**DFS:**
```python
def dfs(node, visited):
    visited.add(node)
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(neighbor, visited)
```

**BFS:**
```python
from collections import deque

queue = deque([start])
visited = {start}
while queue:
    node = queue.popleft()
    for neighbor in graph[node]:
        if neighbor not in visited:
            visited.add(neighbor)
            queue.append(neighbor)
```

## Common Mistakes

❌ **Not marking nodes as visited**
- Infinite loop risk!

❌ **Forgetting to check bounds in grid problems**

## Practice Problems

- [Number of Islands](https://leetcode.com/problems/number-of-islands/)
- [Clone Graph](https://leetcode.com/problems/clone-graph/)
- [Course Schedule](https://leetcode.com/problems/course-schedule/)
- [Word Ladder](https://leetcode.com/problems/word-ladder/)
