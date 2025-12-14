# LeetCode Lab

A simple, beginner-friendly setup for learning LeetCode patterns and building problem-solving skills.

## Quick Start

1. **Pick a problem** on LeetCode.com
2. **Read the pattern guide** in `study/` folder
3. **Solve on LeetCode** (brute force first, then optimize)
4. **If stuck:** Test your code in `scratch.ipynb`
5. **After solving:** Save your notes in `patterns/<pattern>/<problem>.md`
6. **Check it off** in `progress.md`

## Your Workflow

### Step 1: Study the Pattern
Before solving, read the guide:
- `study/01_arrays_hashing.md`
- `study/02_two_pointers.md`
- etc.

Each guide shows:
- What the pattern is
- When to use it
- Brute force approach first
- Optimized solution
- Code templates

### Step 2: Solve on LeetCode
- Start with brute force (get it working!)
- Then optimize using the pattern
- Submit when both pass

### Step 3: Test Locally (if needed)
Open `scratch.ipynb` in Jupyter:
- Write your code
- Test with examples
- Debug before submitting

### Step 4: Save Your Notes
Create a file: `patterns/<pattern>/<problem_id>_<name>.md`

Example: `patterns/01_arrays_hashing/0001_two_sum.md`

Include:
- Problem link
- Your brute force solution
- Your optimized solution
- Key insight you learned

## File Structure

```
leetcode/
├── README.md              <- This file
├── scratch.ipynb          <- Test your code here
├── study/                 <- Pattern guides (18 files)
│   ├── 01_arrays_hashing.md
│   ├── 02_two_pointers.md
│   └── ...
├── patterns/              <- Your solved problems
│   ├── 01_arrays_hashing/
│   │   └── 0001_two_sum.md
│   └── ...
└── progress.md            <- Checklist of completed problems
```

## Pattern Guides

All 18 patterns covered:
- `00_warmups.md` - Basic programming
- `01_arrays_hashing.md` - Hash maps
- `02_two_pointers.md` - Two pointers
- `03_sliding_window.md` - Sliding window
- `04_stack.md` - Stack
- `05_binary_search.md` - Binary search
- `06_linked_list.md` - Linked lists
- `07_trees.md` - Trees
- `08_tries.md` - Tries
- `09_heap_priority_queue.md` - Heaps
- `10_backtracking.md` - Backtracking
- `11_intervals.md` - Intervals
- `12_greedy.md` - Greedy
- `13_graphs.md` - Graphs
- `14_dp_1d.md` - 1D Dynamic Programming
- `15_dp_2d.md` - 2D Dynamic Programming
- `16_bit_manipulation.md` - Bit operations
- `17_math_geometry.md` - Math & geometry

## Tips

- **Always brute force first** - Get it working, then optimize
- **Read the pattern guide** - It shows you the approach
- **Use scratch.ipynb** - Test locally when stuck
- **Document your learning** - Notes help you remember patterns
- **Focus on one pattern at a time** - Master it before moving on

## Example Problem

See `patterns/01_arrays_hashing/0001_two_sum.md` for an example of how to structure your notes.

Happy coding! 🚀
