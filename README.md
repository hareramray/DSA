# 📚 Complete DSA Guide - Data Structures & Algorithms

A comprehensive collection of **88 Data Structures and Algorithms problems** with detailed explanations, Python implementations, complexity analysis, and test cases.

---

## 🎯 Overview

This repository contains **5 Jupyter Notebooks** organized by difficulty level, covering everything from basic arrays to advanced competitive programming topics.

| Level | Notebook | Problems | Topics |
|-------|----------|----------|--------|
| 🟢 Basic | `01_DSA_Basic.ipynb` | 1-16 | Arrays, Strings, Linked Lists, Stacks, Queues, Recursion |
| 🟡 Intermediate | `02_DSA_Intermediate.ipynb` | 17-33 | Trees, BST, Heaps, Hash Tables, Sorting, Binary Search |
| 🟠 Advanced | `03_DSA_Advanced.ipynb` | 34-52 | Dynamic Programming, Graphs, Backtracking, Greedy |
| 🔴 Expert | `04_DSA_Expert.ipynb` | 53-68 | Segment Trees, Tries, Union-Find, Advanced DP |
| 🟣 Extra | `05_DSA_Extra.ipynb` | 69-88 | Bit Manipulation, Matrix, Intervals, Design |

---

## 📊 Statistics

```
Total Problems: 88
├── Easy:   28 problems (32%)
├── Medium: 50 problems (57%)
└── Hard:   10 problems (11%)
```

---

## 🚀 Quick Start

### Prerequisites
- Python 3.7+
- Jupyter Notebook

### Installation

```bash
# Clone/navigate to the directory
cd e:\coding\python\DSA

# Install Jupyter if not already installed
pip install jupyter

# Launch Jupyter Notebook
jupyter notebook
```

### Usage
1. Open any notebook in Jupyter
2. Run cells sequentially with `Shift + Enter`
3. Modify code and experiment with different inputs

---

## 📖 Topics Covered

### 🟢 Part 1: Basic Level

<details>
<summary><b>Arrays</b></summary>

- Array operations (access, insert, delete)
- Two Sum problem
- Kadane's Algorithm (Maximum Subarray)
- Array rotation
- Merging sorted arrays

</details>

<details>
<summary><b>Strings</b></summary>

- Palindrome validation
- Anagram detection
- Longest common prefix

</details>

<details>
<summary><b>Linked Lists</b></summary>

- Singly linked list implementation
- Reverse linked list
- Cycle detection (Floyd's Algorithm)
- Merge sorted linked lists

</details>

<details>
<summary><b>Stacks & Queues</b></summary>

- Stack implementation
- Valid parentheses
- Min Stack (O(1) getMin)
- Queue using two stacks

</details>

<details>
<summary><b>Recursion</b></summary>

- Factorial
- Fibonacci (memoized)
- Fast exponentiation

</details>

---

### 🟡 Part 2: Intermediate Level

<details>
<summary><b>Binary Trees</b></summary>

- Tree traversals (Inorder, Preorder, Postorder)
- Level order traversal (BFS)
- Maximum depth
- Same tree / Symmetric tree

</details>

<details>
<summary><b>Binary Search Trees</b></summary>

- BST validation
- Lowest Common Ancestor

</details>

<details>
<summary><b>Heaps & Priority Queues</b></summary>

- Min/Max heap operations
- Kth largest element
- Top K frequent elements

</details>

<details>
<summary><b>Hash Tables</b></summary>

- Group anagrams
- First unique character

</details>

<details>
<summary><b>Sorting Algorithms</b></summary>

| Algorithm | Time (Avg) | Time (Worst) | Space | Stable |
|-----------|------------|--------------|-------|--------|
| Merge Sort | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(1) | No |

</details>

<details>
<summary><b>Binary Search</b></summary>

- Standard binary search
- Search in rotated array
- Find peak element

</details>

---

### 🟠 Part 3: Advanced Level

<details>
<summary><b>Dynamic Programming</b></summary>

| Problem | Difficulty | Pattern |
|---------|------------|---------|
| Climbing Stairs | Easy | 1D DP |
| Longest Increasing Subsequence | Medium | 1D DP + Binary Search |
| Longest Common Subsequence | Medium | 2D DP |
| 0/1 Knapsack | Medium | 2D DP |
| Coin Change | Medium | Unbounded Knapsack |
| Edit Distance | Hard | 2D DP |
| House Robber | Medium | 1D DP |

</details>

<details>
<summary><b>Graphs</b></summary>

- BFS / DFS traversal
- Number of islands
- Dijkstra's shortest path
- Topological sort

</details>

<details>
<summary><b>Backtracking</b></summary>

- Generate subsets (power set)
- Generate permutations
- N-Queens puzzle
- Word search in grid

</details>

<details>
<summary><b>Greedy Algorithms</b></summary>

- Jump game
- Activity selection

</details>

---

### 🔴 Part 4: Expert Level

<details>
<summary><b>Advanced Graph Algorithms</b></summary>

| Algorithm | Use Case | Time |
|-----------|----------|------|
| Bellman-Ford | Negative weights | O(VE) |
| Floyd-Warshall | All-pairs shortest path | O(V³) |
| Kruskal's MST | Minimum spanning tree | O(E log E) |

</details>

<details>
<summary><b>Segment Trees</b></summary>

- Range sum queries
- Range minimum queries
- Point updates

</details>

<details>
<summary><b>Tries (Prefix Trees)</b></summary>

- Trie implementation
- Word search II

</details>

<details>
<summary><b>Union-Find (DSU)</b></summary>

- Connected components
- Cycle detection
- Path compression + Union by rank

</details>

<details>
<summary><b>Advanced DP</b></summary>

- Bitmask DP (Traveling Salesman)
- Partition equal subset sum
- Longest palindromic subsequence

</details>

<details>
<summary><b>Sliding Window</b></summary>

- Minimum window substring
- Longest substring without repeating
- Container with most water
- Trapping rain water

</details>

---

### 🟣 Part 5: Extra Practice

<details>
<summary><b>Bit Manipulation</b></summary>

| Operation | Code | Description |
|-----------|------|-------------|
| Check odd | `x & 1` | Last bit is 1 |
| Divide by 2 | `x >> 1` | Right shift |
| Multiply by 2 | `x << 1` | Left shift |
| Clear last set bit | `x & (x-1)` | Useful for counting bits |
| Check power of 2 | `x & (x-1) == 0` | Only one bit set |

</details>

<details>
<summary><b>Math</b></summary>

- GCD (Euclidean algorithm)
- LCM
- Sieve of Eratosthenes

</details>

<details>
<summary><b>Matrix</b></summary>

- Rotate image 90°
- Spiral matrix traversal
- Set matrix zeroes

</details>

<details>
<summary><b>Intervals</b></summary>

- Merge intervals
- Insert interval
- Non-overlapping intervals

</details>

<details>
<summary><b>Design</b></summary>

- LRU Cache
- HashMap implementation

</details>

---

## 📋 Complete Problem Index

### By Difficulty

<details>
<summary><b>🟢 Easy (28 problems)</b></summary>

| # | Problem | Topic |
|---|---------|-------|
| 1 | Two Sum | Arrays |
| 4 | Merge Sorted Arrays | Arrays |
| 5 | Valid Palindrome | Strings |
| 6 | Valid Anagram | Strings |
| 7 | Longest Common Prefix | Strings |
| 8 | Reverse Linked List | Linked Lists |
| 9 | Detect Cycle | Linked Lists |
| 10 | Merge Two Sorted Lists | Linked Lists |
| 11 | Valid Parentheses | Stacks |
| 13 | Queue using Stacks | Queues |
| 14 | Factorial | Recursion |
| 15 | Fibonacci | Recursion |
| 17 | Tree Traversals | Trees |
| 19 | Maximum Depth | Trees |
| 20 | Same Tree | Trees |
| 21 | Symmetric Tree | Trees |
| 27 | First Unique Char | Hash |
| 31 | Binary Search | Searching |
| 34 | Climbing Stairs | DP |
| 41 | BFS Traversal | Graphs |
| 42 | DFS Traversal | Graphs |
| 69 | Single Number | Bits |
| 70 | Number of 1 Bits | Bits |
| 71 | Counting Bits | Bits |
| 72 | Missing Number | Math |
| 73 | Power of Two | Bits |
| 74 | GCD | Math |
| 83 | Design HashMap | Design |

</details>

<details>
<summary><b>🟡 Medium (50 problems)</b></summary>

| # | Problem | Topic |
|---|---------|-------|
| 2 | Maximum Subarray | Arrays |
| 3 | Rotate Array | Arrays |
| 12 | Min Stack | Stacks |
| 16 | Power Function | Recursion |
| 18 | Level Order Traversal | Trees |
| 22 | Validate BST | BST |
| 23 | LCA in BST | BST |
| 24 | Kth Largest Element | Heaps |
| 25 | Top K Frequent | Heaps |
| 26 | Group Anagrams | Hash |
| 28 | Merge Sort | Sorting |
| 29 | Quick Sort | Sorting |
| 30 | Heap Sort | Sorting |
| 32 | Search Rotated Array | Searching |
| 33 | Find Peak Element | Searching |
| 35 | LIS | DP |
| 36 | LCS | DP |
| 37 | 0/1 Knapsack | DP |
| 38 | Coin Change | DP |
| 40 | House Robber | DP |
| 43 | Number of Islands | Graphs |
| 44 | Dijkstra's Algorithm | Graphs |
| 45 | Topological Sort | Graphs |
| 46 | Subsets | Backtracking |
| 47 | Permutations | Backtracking |
| 49 | Word Search | Backtracking |
| 50 | Jump Game | Greedy |
| 51 | Activity Selection | Greedy |
| 52 | Max Subarray D&C | D&C |
| 53 | Bellman-Ford | Graphs |
| 54 | Floyd-Warshall | Graphs |
| 55 | Kruskal's MST | Graphs |
| 56 | Range Sum Query Segment Tree | Segment Trees |
| 57 | Range Min Query | Segment Trees |
| 58 | Implement Trie | Tries |
| 60 | Connected Components | Union-Find |
| 61 | Detect Cycle (Graph) | Union-Find |
| 63 | Partition Equal Sum | DP |
| 64 | Longest Palindrome Subseq | DP |
| 66 | Longest Substring No Repeat | Sliding Window |
| 67 | Container Most Water | Two Pointers |
| 75 | Sieve of Eratosthenes | Math |
| 76 | Rotate Image | Matrix |
| 77 | Spiral Matrix | Matrix |
| 78 | Set Matrix Zeroes | Matrix |
| 79 | Merge Intervals | Intervals |
| 80 | Insert Interval | Intervals |
| 81 | Non-overlapping Intervals | Intervals |
| 82 | LRU Cache | Design |
| 84-88 | Misc Problems | Various |

</details>

<details>
<summary><b>🔴 Hard (10 problems)</b></summary>

| # | Problem | Topic |
|---|---------|-------|
| 39 | Edit Distance | DP |
| 48 | N-Queens | Backtracking |
| 59 | Word Search II | Tries |
| 62 | TSP (Bitmask DP) | Advanced DP |
| 65 | Minimum Window Substring | Sliding Window |
| 68 | Trapping Rain Water | Two Pointers |

</details>

---

## 🧠 Algorithm Cheat Sheet

### Time Complexity Reference

| Data Structure | Access | Search | Insert | Delete |
|----------------|--------|--------|--------|--------|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1) | O(1) |
| Stack | O(n) | O(n) | O(1) | O(1) |
| Queue | O(n) | O(n) | O(1) | O(1) |
| Hash Table | - | O(1) | O(1) | O(1) |
| BST | O(log n) | O(log n) | O(log n) | O(log n) |
| Heap | - | O(n) | O(log n) | O(log n) |

### Sorting Complexity

| Algorithm | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Bubble | O(n) | O(n²) | O(n²) | O(1) |
| Selection | O(n²) | O(n²) | O(n²) | O(1) |
| Insertion | O(n) | O(n²) | O(n²) | O(1) |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) |

### Graph Algorithm Complexity

| Algorithm | Time | Space | Use Case |
|-----------|------|-------|----------|
| BFS | O(V+E) | O(V) | Shortest path (unweighted) |
| DFS | O(V+E) | O(V) | Traversal, cycle detection |
| Dijkstra | O((V+E) log V) | O(V) | Shortest path (weighted, positive) |
| Bellman-Ford | O(VE) | O(V) | Shortest path (negative weights) |
| Floyd-Warshall | O(V³) | O(V²) | All-pairs shortest path |
| Kruskal | O(E log E) | O(V) | Minimum spanning tree |
| Topological Sort | O(V+E) | O(V) | DAG ordering |

---

## 📝 Tips for Practice

### Problem-Solving Approach

1. **Understand** - Read the problem carefully, identify inputs/outputs
2. **Plan** - Think of approaches, identify patterns
3. **Code** - Write clean, documented code
4. **Test** - Run through examples, edge cases
5. **Optimize** - Can you improve time/space complexity?

### Common Patterns

| Pattern | When to Use | Example Problems |
|---------|-------------|------------------|
| Two Pointers | Sorted arrays, finding pairs | Two Sum, Container Water |
| Sliding Window | Subarray/substring problems | Min Window, Longest Substring |
| Fast & Slow Pointers | Cycle detection | Linked List Cycle |
| Binary Search | Sorted data, optimization | Search Rotated, Find Peak |
| BFS | Shortest path, level-order | Islands, Level Order |
| DFS | Explore all paths | Backtracking, Tree traversals |
| Dynamic Programming | Optimal substructure, overlapping subproblems | Knapsack, LCS, LIS |
| Greedy | Local optimal → Global optimal | Activity Selection, Jump Game |

---

## 🤝 Contributing

Feel free to:
- Add new problems
- Improve existing solutions
- Add more test cases
- Fix bugs

---

## 📄 License

This project is open source and available for educational purposes.

---

## 🙏 Acknowledgments

- LeetCode for problem inspiration
- GeeksforGeeks for algorithm references
- Various competitive programming resources

---

**Happy Coding!** 🚀

*Created with ❤️ for DSA learners*
