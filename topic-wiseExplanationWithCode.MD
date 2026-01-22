# Data Structures & Algorithms - Topic-wise Explanation with Code

## 1. Arrays

### Overview
- **What**: Continuous memory, index-based storage
- **Access**: O(1)
- **Insert/Delete (middle)**: O(n)
- **Use when**: You need fast access to elements

### Code Example

```python
# Creating and accessing arrays
arr = [10, 20, 30]
print(arr[1])      # Output: 20

# Operations
arr.append(40)     # Add at end
arr.insert(1, 15)  # Insert at index 1
arr.remove(20)     # Delete value 20
```

---

## 2. Strings

### Overview
- **What**: Arrays of characters
- **Immutable**: Cannot change individual characters in Python strings

### Code Example

```python
s = "hello"
print(s[0])          # Output: h
print(s[::-1])       # Output: olleh (reverse)
print(s.upper())     # Output: HELLO
```

### Common Problems
- ✅ Palindrome check
- ✅ Anagram detection
- ✅ Substring search

---

## 3. Linked List (LL)

### Definition
A sequence of nodes where each node points to the next node. Unlike arrays, it's not continuous in memory.

### Types
1. **Singly Linked List**: Points to next node only
2. **Doubly Linked List**: Points to next & previous
3. **Circular Linked List**: Last node points back to first

### Visual Example
```
10 → 20 → 30 → None
```

### Characteristics
- ✅ Insert/delete anywhere easily (no shifting like arrays)
- ⏱️ Traversal is linear: O(n)
- **Use when**: Frequent insertions/deletions, memory fragmentation is okay

### Code Example

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

# Creating a linked list
head = Node(10)
head.next = Node(20)
head.next.next = Node(30)

# Insert at head
new = Node(5)
new.next = head
head = new
# Result: 5 → 10 → 20 → 30 → None
```

---

## 4. Stack (LIFO - Last In First Out)

### Overview
- **Principle**: Last In, First Out
- **Operations**: Push (add), Pop (remove from top)

### Code Example

```python
stack = []

stack.append(10)     # Push 10
stack.append(20)     # Push 20
print(stack.pop())   # Output: 20 (removes and returns top)
```

### Applications
- 🔙 **Undo** operations
- 🧮 **Expression evaluation** (postfix, infix)
- 🔁 **Recursion** management
- ✅ **Bracket matching**

---

## 5. Queue (FIFO - First In First Out)

### Overview
- **Principle**: First In, First Out
- **Operations**: Enqueue (add at rear), Dequeue (remove from front)

### Code Example

```python
from collections import deque

q = deque()
q.append(10)         # Enqueue 10
q.append(20)         # Enqueue 20
print(q.popleft())   # Output: 10 (dequeue)
```

### Applications
- 📋 **Scheduling** (CPU, Disk)
- 🌊 **BFS** (Breadth-First Search)
- 🖨️ **Print queue**
- 🎮 **Game turn management**

---

## 6. Searching

### Linear Search
- **Time Complexity**: O(n)
- **Use**: Unsorted arrays

```python
def linear_search(arr, x):
    for i in arr:
        if i == x:
            return True
    return False
```

### Binary Search
- **Time Complexity**: O(log n)
- **Requirement**: Sorted array
- **Strategy**: Divide and conquer

```python
def binary_search(arr, x):
    l, r = 0, len(arr) - 1
    
    while l <= r:
        mid = (l + r) // 2
        
        if arr[mid] == x:
            return True
        elif arr[mid] < x:
            l = mid + 1
        else:
            r = mid - 1
    
    return False
```

---

## 7. Sorting

### Bubble Sort
- **Time Complexity**: O(n²)
- **Use**: Learning purposes only
- **Strategy**: Repeatedly swap adjacent elements if they're in wrong order

```python
def bubble_sort(arr):
    for i in range(len(arr)):
        for j in range(len(arr) - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
```

### Merge Sort
- **Time Complexity**: O(n log n)
- **Strategy**: Divide and conquer
- **Stable**: Yes

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    
    return merge(left, right)

def merge(a, b):
    res = []
    i = j = 0
    
    while i < len(a) and j < len(b):
        if a[i] < b[j]:
            res.append(a[i])
            i += 1
        else:
            res.append(b[j])
            j += 1
    
    return res + a[i:] + b[j:]
```

---

## 8. Hash Table (Hash Map / Dictionary)

### Definition
Stores key-value pairs and uses a hash function to quickly find a value by key.

### Why Care?
- ⚡ **Extremely fast lookup** (average O(1))
- 🐍 Dictionaries in Python
- ☕ Maps in Java
- 📜 Objects in JavaScript

### How It Works
```
Key → Hash Function → Index in Array → Value Stored
```
- **Collisions** handled by chaining or open addressing

### Code Example

```python
# Creating a hash table (dictionary)
hash_table = {}
hash_table["name"] = "Misbah"
hash_table["age"] = 18

print(hash_table["name"])  # Output: Misbah

# Frequency counter
mp = {}
mp["apple"] = 3
mp["banana"] = 2

print(mp["apple"])  # Output: 3
```

### Time Complexity
- **Average**: O(1)
- **Worst**: O(n) (with many collisions)

### Use Cases
- 📊 **Frequency count**
- 🔍 **Fast lookup**
- 💾 **Caching**
- 👤 **User IDs → profiles**

---

## 9. Recursion

### Definition
A function that calls itself to solve a problem by breaking it into smaller sub-problems.

### Key Components
1. **Base case**: Stopping condition
2. **Recursive case**: Function calls itself

### Code Example

```python
def factorial(n):
    # Base case
    if n == 0:
        return 1
    
    # Recursive case
    return n * factorial(n - 1)

# Example: factorial(5) = 5 * 4 * 3 * 2 * 1 = 120
```

### Used In
- 🌳 **Trees** (traversal)
- 🗺️ **Graphs** (DFS)
- 🎯 **Dynamic Programming**
- 🔄 **Backtracking**

---

## 10. Binary Search Tree (BST)

### Definition
A special kind of binary tree where:
- **Left child < Parent < Right child**
- All values in left subtree < node
- All values in right subtree > node

### Why Care?
Makes searching super fast (O(log n) on balanced BSTs).

### Visual Example
```
       10
      /  \
     5    15
    / \     \
   3   7     20
```

**Search Example**: To find 7:
1. Start at 10
2. 7 < 10, go left
3. Find 7 ✅

### Operations
- ➕ **Insert**: O(log n) average
- ➖ **Delete**: O(log n) average
- 🔍 **Search**: O(log n) average
- 📋 **Inorder traversal**: Gives sorted data

### Code Example

```python
class Node:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None

# Creating a BST
root = Node(10)
root.left = Node(5)
root.right = Node(15)
root.left.left = Node(3)
root.left.right = Node(7)
root.right.right = Node(20)

# Inorder traversal (gives sorted output)
def inorder(node):
    if not node:
        return
    
    inorder(node.left)
    print(node.val, end=' ')
    inorder(node.right)

# Output: 3 5 7 10 15 20
```

---

## 11. Heap (Priority Queue)

### Definition
- **Min Heap**: Parent is smaller than children
- **Max Heap**: Parent is larger than children
- **Complete Binary Tree**: All levels filled except possibly the last

### Time Complexity
- **Insert**: O(log n)
- **Extract Min/Max**: O(log n)
- **Peek**: O(1)

### Code Example

```python
import heapq

# Python's heapq implements min heap by default
heap = []

# Push elements
heapq.heappush(heap, 10)
heapq.heappush(heap, 5)
heapq.heappush(heap, 20)

# Pop smallest element
print(heapq.heappop(heap))  # Output: 5
print(heapq.heappop(heap))  # Output: 10
```

### Applications
- 🔝 **K largest/smallest elements**
- 📊 **Priority scheduling**
- 🎯 **Dijkstra's algorithm**
- 🔀 **Merge K sorted lists**

---

## 12. Graph (BFS & DFS)

### Definition
A collection of nodes (vertices) connected by edges.

### Representation
```python
# Adjacency list
graph = {
    1: [2, 3],
    2: [4],
    3: [],
    4: []
}
```

### BFS (Breadth-First Search)
- **Strategy**: Level by level exploration
- **Uses**: Queue
- **Time**: O(V + E)

```python
from collections import deque

def bfs(start):
    visited = set()
    q = deque([start])
    
    while q:
        node = q.popleft()
        if node not in visited:
            print(node, end=' ')
            visited.add(node)
            q.extend(graph[node])
```

### DFS (Depth-First Search)
- **Strategy**: Go as deep as possible first
- **Uses**: Recursion/Stack
- **Time**: O(V + E)

```python
def dfs(node, visited=None):
    if visited is None:
        visited = set()
    
    if node in visited:
        return
    
    print(node, end=' ')
    visited.add(node)
    
    for neighbor in graph[node]:
        dfs(neighbor, visited)
```

### Applications
- 🔍 **Pathfinding**
- 🔁 **Cycle detection**
- 🌐 **Social networks**
- 🗺️ **Web crawlers**

---

## 13. Dynamic Programming (DP)

### Definition
Optimization technique that stores results of subproblems to avoid redundant calculations.

### Two Approaches
1. **Memoization** (Top-down): Recursion + caching
2. **Tabulation** (Bottom-up): Iterative + table

### Example: Fibonacci

#### Naive Recursion (Exponential)
```python
def fib_naive(n):
    if n <= 1:
        return n
    return fib_naive(n-1) + fib_naive(n-2)
# Time: O(2^n) - Very slow!
```

#### DP Solution (Linear)
```python
def fib(n):
    if n <= 1:
        return n
    
    dp = [0] * (n + 1)
    dp[1] = 1
    
    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]
    
    return dp[n]
# Time: O(n)
# Space: O(n)
```

#### Space-Optimized
```python
def fib_optimized(n):
    if n <= 1:
        return n
    
    prev, curr = 0, 1
    
    for i in range(2, n + 1):
        prev, curr = curr, prev + curr
    
    return curr
# Time: O(n)
# Space: O(1)
```

### Common DP Problems
- 🪜 **Climbing stairs**
- 🎒 **Knapsack problem**
- 💰 **Coin change**
- 🔤 **Longest common subsequence**
- 📊 **Matrix chain multiplication**

---

## Summary

This guide covers the fundamental data structures and algorithms you need to master for:
- 💼 Technical interviews
- 🏆 Competitive programming
- 🚀 Building scalable systems

**Remember**: Understanding > Memorization. Practice daily! 💪
