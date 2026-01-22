# Data Structures & Algorithms - Complete Guide

## 1. What is DSA (in human language)

**Data Structure** → how you store data  
_(array, list, stack, tree… your data's apartment)_

**Algorithm** → how you use that data  
_(searching, sorting, traversing… your data's daily routine)_

> **Good structure + good algorithm = fast, scalable program**  
> **Bad ones = your app crying under 100 users.**

---

## 2. Core Data Structures (must know)

### Linear Data Structures

| Structure   | What it is              | When to use            |
| ----------- | ----------------------- | ---------------------- |
| Array       | Fixed size, index-based | Fast access            |
| Linked List | Nodes + pointers        | Frequent insert/delete |
| Stack       | LIFO                    | Undo, recursion        |
| Queue       | FIFO                    | Scheduling, buffering  |
| Deque       | Both ends               | Advanced queues        |

### Non-Linear Data Structures

| Structure   | Use                     |
| ----------- | ----------------------- |
| Tree        | Hierarchical data       |
| Binary Tree | Base of many structures |
| BST         | Sorted searching        |
| Heap        | Priority queue          |
| Graph       | Networks, maps          |
| Hash Table  | Fast lookup             |

---

## 3. Time & Space Complexity (Big-O)

> Because "works" is not enough. It must work **fast**.

| Complexity | Meaning   | Example                |
| ---------- | --------- | ---------------------- |
| O(1)       | Constant  | Array access           |
| O(log n)   | Very fast | Binary search          |
| O(n)       | Linear    | Linear search          |
| O(n log n) | Good      | Merge sort, Quick sort |
| O(n²)      | Pain      | Bubble sort            |
| O(2ⁿ)      | Disaster  | Recursive Fibonacci    |

---

## 4. Core Algorithms

### Searching
- **Linear Search** - O(n)
- **Binary Search** - O(log n)

### Sorting
- **Bubble Sort** (learning only) - O(n²)
- **Selection Sort** - O(n²)
- **Insertion Sort** - O(n²)
- **Merge Sort** - O(n log n)
- **Quick Sort** - O(n log n) average
- **Heap Sort** - O(n log n)

### Advanced Techniques
- **Recursion & Divide and Conquer**
- **Greedy Algorithms**
- **Dynamic Programming**

### Graph Algorithms
- **BFS** (Breadth-First Search)
- **DFS** (Depth-First Search)
- **Dijkstra** (Shortest Path)
- **Kruskal** (MST)
- **Prim** (MST)

---

## 5. DSA Learning Order (smart path)

> Follow this instead of chaos:

1. **Arrays & Strings**
2. **Linked Lists**
3. **Stack & Queue**
4. **Recursion**
5. **Searching & Sorting**
6. **Hashing**
7. **Trees**
8. **Heaps**
9. **Graphs**
10. **Dynamic Programming**

---

## 6. Language Choice

Since you already play with:

- **C/C++** → best for deep understanding
- **Java** → interviews & enterprise
- **Python** → fastest to practice

> Pick one. Not all three at once unless you enjoy suffering.

---

## 7. Quick Example: Stack

```python
stack = []
stack.append(10)
stack.append(20)
stack.pop()   # removes 20
```

**LIFO in action.** Last in, first out. Like regrets.

---

## 8. Why DSA Actually Matters

- ✅ **Cracking interviews**
- ✅ **Writing scalable systems**
- ✅ **Competitive programming**
- ✅ **ML pipelines**
- ✅ **Backend systems**
- ✅ **Game engines**

> Basically everything that isn't a calculator.