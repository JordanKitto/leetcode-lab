# Linked List

## What is it?

Nodes connected in a chain. Each node has data and a pointer to the next node. Unlike arrays, you can't jump to the middle - you must follow the chain.

**Think of it like:** A treasure hunt - each clue points to the next clue.

## When to use it

- Dynamic size (can grow/shrink easily)
- Frequent insertion/deletion
- Don't need random access
- Foundation for trees/graphs

## The Pattern

**Basic structure:**
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

**Traversal:**
```python
current = head
while current:
    # Process current
    current = current.next
```

## Brute Force First

**Problem:** Reverse a linked list

**Brute force (convert to array, reverse, rebuild):**
```python
def reverse_list(head):
    # Convert to array
    values = []
    current = head
    while current:
        values.append(current.val)
        current = current.next
    
    # Reverse array
    values.reverse()
    
    # Rebuild list
    dummy = ListNode(0)
    current = dummy
    for val in values:
        current.next = ListNode(val)
        current = current.next
    
    return dummy.next
```
**Time:** O(n)  
**Space:** O(n) - storing all values

## Optimized Solution

**In-place reversal:**
```python
def reverse_list(head):
    prev = None
    current = head
    
    while current:
        next_node = current.next  # Save next
        current.next = prev       # Reverse pointer
        prev = current            # Move prev forward
        current = next_node       # Move current forward
    
    return prev  # New head
```
**Time:** O(n)  
**Space:** O(1) - no extra storage!

**Key insight:** As you traverse, point each node backward instead of forward.

## Code Template

**Two pointers (fast/slow):**
```python
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
# slow is at middle
```

**Dummy node pattern:**
```python
dummy = ListNode(0)
dummy.next = head
current = dummy
# Now you can modify without worrying about head
return dummy.next
```

## Common Mistakes

❌ **Losing reference to next node**
```python
current.next = prev  # Before this, save: next_node = current.next
```

❌ **Not handling empty list**
```python
if not head:
    return None
```

❌ **Not updating head when inserting at beginning**
- Use dummy node to simplify

## Practice Problems

- [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) - Classic
- [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) - Two pointers
- [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) - Fast/slow
- [Remove Nth Node From End](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) - Two pointers with gap
