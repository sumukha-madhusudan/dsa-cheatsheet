# DSA Cheatsheet

A comprehensive guide to Data Structures and Algorithms with time and space complexities.

---

## Table of Contents
1. [Array Operations](#array-operations)
2. [Linked Lists](#linked-lists)
3. [Stacks](#stacks)
4. [Queues](#queues)
5. [Trees](#trees)
6. [Graphs](#graphs)
7. [Hash Tables](#hash-tables)
8. [Heaps](#heaps)
9. [Sorting Algorithms](#sorting-algorithms)
10. [Searching Algorithms](#searching-algorithms)
11. [Dynamic Programming](#dynamic-programming)
12. [Common Patterns](#common-patterns)

---

## Array Operations

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Access by index | O(1) | O(1) | Direct memory access |
| Search (unsorted) | O(n) | O(1) | Linear scan |
| Search (sorted) | O(log n) | O(1) | Binary search |
| Insert at beginning | O(n) | O(n) | Shift all elements |
| Insert at end | O(1) amortized | O(1) | Dynamic array |
| Insert at middle | O(n) | O(n) | Shift elements |
| Delete at beginning | O(n) | O(n) | Shift all elements |
| Delete at end | O(1) | O(1) | Simple removal |
| Delete at middle | O(n) | O(n) | Shift elements |

### Common Array Techniques
- **Two Pointers**: Solve sorted array problems
- **Sliding Window**: Find subarrays/substrings with properties
- **Prefix Sum**: Quick range sum queries
- **Difference Array**: Efficient range updates

---

## Linked Lists

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Access | O(n) | O(1) | Must traverse |
| Search | O(n) | O(1) | Linear search |
| Insert | O(1)* | O(1) | *After finding position |
| Delete | O(1)* | O(1) | *After finding position |
| Reverse | O(n) | O(1) | Iterative or recursive |

### Linked List Types
- **Singly Linked List**: One pointer forward
- **Doubly Linked List**: Pointers both ways
- **Circular Linked List**: Last node points to first

### Common Patterns
- **Floyd's Cycle Detection**: Detect loops in O(n) time, O(1) space
- **Reverse in-place**: Iterative reversal
- **Merge sorted lists**: Two-pointer merge

---

## Stacks

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Push | O(1) | O(1) | Add to top |
| Pop | O(1) | O(1) | Remove from top |
| Peek | O(1) | O(1) | View top element |

### Stack Applications
- **Expression evaluation**: Infix, postfix, prefix
- **Backtracking**: DFS, recursion simulation
- **Matching brackets**: Validate parentheses
- **Undo/Redo**: History management
- **Monotonic Stack**: Find next/previous greater/smaller element

### Monotonic Stack Pattern
```
for num in nums:
    while stack and stack[-1] < num:
        # Process stack[-1] before num
        stack.pop()
    stack.append(num)
```

---

## Queues

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Enqueue | O(1) | O(1) | Add to rear |
| Dequeue | O(1) | O(1) | Remove from front |
| Peek | O(1) | O(1) | View front element |

### Queue Types
- **Simple Queue**: FIFO
- **Priority Queue**: Min/Max heap based
- **Deque (Double-ended)**: Add/remove both ends
- **Circular Queue**: Wrap around buffer

### Queue Applications
- **BFS**: Level-order traversal
- **Task scheduling**: Process in order
- **Load balancing**: Distribute requests
- **Sliding window**: With deque

---

## Trees

### Binary Search Tree (BST)

| Operation | Average | Worst | Notes |
|-----------|---------|-------|-------|
| Search | O(log n) | O(n) | Balanced vs skewed |
| Insert | O(log n) | O(n) | Maintain property |
| Delete | O(log n) | O(n) | Handle 3 cases |
| Space | O(n) | O(n) | Storage |

**BST Property**: Left < Parent ≤ Right

### Balanced Trees

- **AVL Tree**: Height difference ≤ 1, rotations required
- **Red-Black Tree**: Color-based balance, fewer rotations
- **B-Tree**: Multi-way tree, used in databases

### Tree Traversals

| Traversal | Order | Use Case |
|-----------|-------|----------|
| In-order | Left → Root → Right | BST sorted output |
| Pre-order | Root → Left → Right | Copy tree |
| Post-order | Left → Right → Root | Delete tree |
| Level-order | Top to bottom | BFS |

### Common Tree Patterns
- **LCA (Lowest Common Ancestor)**: Binary Search / DFS
- **Path Sum**: DFS with accumulator
- **Serialize/Deserialize**: Pre-order + markers
- **Validate BST**: Track min/max bounds

---

## Graphs

### Representations

| Type | Space | Edge Insert | Edge Query |
|------|-------|------------|-----------|
| Adjacency List | O(V+E) | O(1) | O(degree) |
| Adjacency Matrix | O(V²) | O(1) | O(1) |
| Edge List | O(E) | O(1) | O(E) |

### Graph Traversals

**DFS (Depth-First Search)**
```
Time: O(V + E)
Space: O(V) - recursion stack
Use: Connected components, cycles, topological sort
```

**BFS (Breadth-First Search)**
```
Time: O(V + E)
Space: O(V) - queue
Use: Shortest path (unweighted), level-order
```

### Shortest Path

| Algorithm | Weights | Time | Space | Notes |
|-----------|---------|------|-------|-------|
| BFS | Unweighted | O(V+E) | O(V) | Simple queue |
| Dijkstra | Positive | O((V+E)log V) | O(V) | Priority queue |
| Bellman-Ford | Any | O(VE) | O(V) | Detect negatives |
| Floyd-Warshall | Any | O(V³) | O(V²) | All pairs |

### Minimum Spanning Tree

| Algorithm | Time | Space |
|-----------|------|-------|
| Kruskal | O(E log E) | O(V) |
| Prim | O((V+E)log V) | O(V) |

### Topological Sort
```
Time: O(V + E)
Space: O(V)
Condition: DAG (no cycles)
Methods: DFS, Kahn's algorithm (BFS)
```

---

## Hash Tables

| Operation | Average | Worst | Notes |
|-----------|---------|-------|-------|
| Insert | O(1) | O(n) | Hash collision |
| Delete | O(1) | O(n) | Hash collision |
| Search | O(1) | O(n) | Hash collision |
| Space | O(n) | O(n) | Storage |

### Collision Resolution
- **Chaining**: Store list at each bucket
- **Open Addressing**: Find next empty slot (linear, quadratic, double hash)
- **Cuckoo Hashing**: Multiple hash functions

### Common Patterns
- **Frequency Map**: Count elements
- **Two-sum**: Hash map for complement
- **Anagrams**: Sorted string as key
- **LRU Cache**: HashMap + Doubly Linked List

---

## Heaps

### Binary Heap

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Insert | O(log n) | O(1) | Bubble up |
| Delete min/max | O(log n) | O(1) | Bubble down |
| Peek min/max | O(1) | O(1) | Root access |
| Build heap | O(n) | O(1) | Heapify |
| Space | O(n) | O(n) | Array storage |

### Heap Types
- **Min Heap**: Parent ≤ children
- **Max Heap**: Parent ≥ children
- **Complete Binary Tree**: All levels full except last

### Heap Applications
- **Priority Queue**: Min/Max operations
- **Dijkstra's Algorithm**: Shortest path
- **Huffman Coding**: Compression
- **Heap Sort**: In-place sorting O(n log n)
- **Top K Elements**: Most frequent, largest, etc.

---

## Sorting Algorithms

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | ✓ |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | ✗ |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | ✓ |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | ✓ |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | ✗ |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | ✗ |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | ✓ |
| Radix Sort | O(nk) | O(nk) | O(nk) | O(n+k) | ✓ |

### Quick Sort Optimization
- **Random Pivot**: Avoid worst case O(n²)
- **Median-of-Three**: Better pivot selection
- **3-Way Partition**: Handle duplicates

### When to Use
- **Nearly sorted**: Insertion Sort
- **Stability needed**: Merge Sort
- **Average performance**: Quick Sort
- **Guaranteed O(n log n)**: Merge Sort or Heap Sort
- **Space critical**: Heap Sort or Quick Sort

---

## Searching Algorithms

### Binary Search

```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

- **Time**: O(log n)
- **Space**: O(1) - iterative
- **Requires**: Sorted array
- **Variations**: Find first/last occurrence, rotated array

### Linear Search

- **Time**: O(n)
- **Space**: O(1)
- **Use**: Unsorted arrays, small arrays

---

## Dynamic Programming

### Core Concept
- **Optimal Substructure**: Optimal solution contains optimal subsolutions
- **Overlapping Subproblems**: Same subproblems solved multiple times
- **Memoization**: Top-down, remember computed results
- **Tabulation**: Bottom-up, build solution iteratively

### DP Pattern

1. **Define state**: What does dp[i] represent?
2. **Base case**: Initial values
3. **Recurrence**: Relationship between states
4. **Answer**: Extract result from DP table

### Common DP Problems

| Problem | State | Complexity |
|---------|-------|-----------|
| Fibonacci | dp[i] = previous two | O(n) time, O(n) space |
| 0/1 Knapsack | dp[i][w] = max value | O(nw) time, O(nw) space |
| LIS | dp[i] = longest ending at i | O(n²) or O(n log n) |
| LCS | dp[i][j] = common length | O(mn) time, O(mn) space |
| Edit Distance | dp[i][j] = min ops | O(mn) time, O(mn) space |
| Coin Change | dp[i] = min coins | O(nw) time, O(n) space |
| House Robber | dp[i] = max sum | O(n) time, O(1) space |
| Matrix Chain | dp[i][j] = min mults | O(n³) time, O(n²) space |

### Space Optimization
- **1D DP**: Use rolling arrays instead of 2D
- **Sliding Window**: Keep only necessary states
- **Fibonacci Pairs**: Keep only last two values

---

## Common Patterns

### Two Pointers
```
Use for: Sorted array problems, removing elements
Example: Sum to target, container with most water
Time: O(n), Space: O(1)
```

### Sliding Window
```
Use for: Subarray/substring problems with criteria
Example: Max/min substring, longest without repeats
Time: O(n), Space: O(k) for window
```

### Binary Search
```
Use for: Sorted data, minimize/maximize search space
Variations: Find target, find boundary, search space
Time: O(log n), Space: O(1)
```

### BFS
```
Use for: Shortest path (unweighted), level-order
Time: O(V+E), Space: O(V)
Data structure: Queue
```

### DFS
```
Use for: Connected components, cycles, backtracking
Time: O(V+E), Space: O(V) - recursion stack
Data structure: Stack or recursion
```

### Backtracking
```
Use for: All permutations, combinations, subsets
Pattern: Try option → Recurse → Undo
Time: O(2^n) or O(n!), Space: O(n) recursion
```

### Union-Find (Disjoint Set Union)
```
Use for: Connected components, cycle detection
Operations:
  - Find(x): O(α(n)) with path compression
  - Union(x,y): O(α(n)) with union by rank
Space: O(n)
```

### Greedy Algorithm
```
Use for: Optimal substructure, safe choices
Prove: Greedy choice is optimal
Example: Activity selection, Huffman coding
```

### Divide and Conquer
```
Pattern: Divide → Solve subproblems → Combine
Example: Merge sort, quick sort, binary search
Recurrence: T(n) = aT(n/b) + f(n)
```

---

## Complexity Cheat Sheet

### Time Complexities (from fastest to slowest)
```
O(1) - Constant
O(log n) - Logarithmic (binary search)
O(n) - Linear
O(n log n) - Linearithmic (merge sort)
O(n²) - Quadratic (nested loops)
O(n³) - Cubic (triple nested loops)
O(2^n) - Exponential (subsets, combinations)
O(n!) - Factorial (permutations)
```

### Space Complexities
```
O(1) - Constant space
O(log n) - Recursion depth
O(n) - Linear space (arrays, lists)
O(n²) - 2D arrays
O(2^n) - Exponential (all subsets)
```

### Master Theorem
For T(n) = aT(n/b) + f(n):
- If f(n) = O(n^(log_b(a)-ε)): **T(n) = O(n^log_b(a))**
- If f(n) = Θ(n^log_b(a)): **T(n) = O(n^log_b(a) * log n)**
- If f(n) = Ω(n^(log_b(a)+ε)): **T(n) = O(f(n))**

---

## Quick Reference

### Data Structure Selection
| Problem Type | Best Choice |
|--------------|-------------|
| Frequency counting | Hash Map |
| Priority access | Heap/Priority Queue |
| Maintain order | Sorted array or BST |
| Undo/Redo | Stack |
| FIFO processing | Queue |
| Connected components | Union-Find |
| Shortest path | BFS (unweighted), Dijkstra (weighted) |
| All pairs shortest | Floyd-Warshall |
| Detect cycle | DFS or Union-Find |
| Permutations/Combinations | Backtracking |

### Problem Solving Framework
1. **Understand**: Read carefully, identify constraints
2. **Examples**: Work through small examples
3. **Brute Force**: Solve inefficiently first
4. **Optimize**: Identify redundancy, improve
5. **Implement**: Code the solution
6. **Test**: Edge cases, large inputs

---

## Interview Tips
- Start with brute force, optimize gradually
- Communicate complexity analysis clearly
- Use examples to verify logic
- Consider edge cases early
- Space-time tradeoffs matter
- Practice similar problems
- Explain trade-offs between approaches

---

**Last Updated**: 2025
**Version**: 1.0
