# Tries (Prefix Tree)

## What is it?

Tree structure optimized for strings. Words with common prefixes share the same path. Perfect for autocomplete and prefix matching.

**Think of it like:** A dictionary organized by first letter, then second letter, etc.

## When to use it

- Prefix matching ("find all words starting with 'cat'")
- Autocomplete
- Word search problems
- String prefix problems

## The Pattern

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True
```

## Brute Force First

**Problem:** Check if word exists

**Brute force:**
```python
words = ["cat", "dog", "car"]

def search(word):
    return word in words  # O(n) for each search
```
**Time:** O(n) per search  
**Space:** O(n)

## Optimized Solution

**Trie search:**
```python
def search(self, word):
    node = self.root
    for char in word:
        if char not in node.children:
            return False
        node = node.children[char]
    return node.is_end
```
**Time:** O(m) where m = word length (not total words!)  
**Space:** O(n) - but shared prefixes stored once

**Key insight:** Search time depends on word length, not number of words!

## Code Template

```python
def search_prefix(self, prefix):
    node = self.root
    for char in prefix:
        if char not in node.children:
            return []
        node = node.children[char]
    
    # Find all words from this node
    results = []
    self._dfs(node, prefix, results)
    return results
```

## Common Mistakes

❌ **Forgetting to mark `is_end = True`**
- This marks where words end

❌ **Not checking `is_end` in search**
- `is_end` distinguishes between prefix and complete word

## Practice Problems

- [Implement Trie](https://leetcode.com/problems/implement-trie-prefix-tree/)
- [Word Search II](https://leetcode.com/problems/word-search-ii/)
- [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/)
