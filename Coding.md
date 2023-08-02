## Arrays

## Question #1 Google Interview Question Two Sum (Easy)

### Two Sum Leetcode Question

Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

You can return the answer in any order.

 
```javascript
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: Because nums[0] + nums[1] == 9, we return [0, 1].

```

###  Brute Force Solution Code Repl - Two pointer approach

```javascript
var twoSum = function(nums, target) {
    for( let i = 0; i<nums.length; i++){
        let numToFind = target - nums[i];
        for( let j = i+1; j<nums.length; j++){
            if( nums[j] === numToFind) return [i, j]
        }
    }
    return null
};

```
###  Optimal Solution Code Repl

```javascript

var twoSum = function(nums, target) {
    let map = {}
    for( let i=0; i<nums.length; i++){
        let complement= target - nums[i];
        if( nums[i] in map) return [map[nums[i]], i]
        map[complement] = i;
    }
    return null
};


```

### Explanation:

The programming approach used in the above code is based on the concept of a "complement" and the efficient utilization of a JavaScript object (map) for storing and retrieving information during the iteration of the `nums` array.

Let's break down the programming approach step by step:

1. **Complement Concept:**
   - The core idea of this approach is to find pairs of numbers in the `nums` array that add up to the given `target`.
   - For each element `nums[i]` in the array, we calculate its "complement" by subtracting it from the `target`, i.e., `find = target - nums[i]`.
   - If the `find` value exists in the array (i.e., it is a complement to the current element), we know we have found a pair of numbers that add up to the target.

2. **Using a JavaScript Object (Map):**
   - The `map` object is used to efficiently store information about the complements and their corresponding indices encountered during the array iteration.
   - During the loop, we check if the current element `nums[i]` is already a key in the `map`.
   - If it is, that means we have already seen the complement of the current element earlier in the array. We found a pair, and we return the indices of both elements.

3. **Iterating through the Array:**
   - The code uses a `for` loop to iterate through the `nums` array, starting from the first element (`i = 0`) and ending at the last element (`i = nums.length - 1`).
   - For each iteration, the code calculates the `find` value and checks if it already exists in the `map`.

4. **Efficient Storing and Retrieval:**
   - As it iterates through the array, the code uses the `map` object to efficiently store the information about the complement and its index.
   - If the `find` value (complement) exists in the `map`, it means we found a matching pair, and we return the indices of the elements forming the sum.

5. **Early Exit (Return):**
   - The code utilizes the `return` statement inside the loop when a pair is found, allowing it to exit early once a match is discovered.
   - This ensures that we only continue searching until we find the first valid pair, making the code more efficient.

6. **No Pair Found:**
   - If the loop finishes without finding a valid pair, the function returns `null` to indicate that there is no such pair of numbers in the array that adds up to the given `target`.

By using the complement concept and leveraging the power of a JavaScript object (map), this approach achieves a time complexity of O(n) – making it an efficient solution to the problem of finding pairs of numbers with a given sum in an array.

## Question #2 Container With Most Water (Medium)
### Container With Most Water Leetcode Question
### Brute Force Solution Code Repl
### Optimal Solution Code Repl


## Question #3 Trapping Rainwater (Hard)
### Trapping Rainwater Leetcode Question
### Brute Force Solution Code Repl
### Optimal Solution Code Repl


Strings
Question #4 Backspace String Compare (Easy)
● Typed Out Strings Leetcode Question
● Brute Force Solution Code Repl
● Optimal Solution Code Repl
Question #5 Longest Substring Without Repeating Characters (Medium)
● Longest Substring Without Repeating Characters Leetcode Question
● Brute Force Solution Code Repl
● Optimal Solution Code Repl
Palindromes
Question #6a Valid Palindrome(Easy)
● Valid Palindrome Leetcode Question
● Solution #1 - Two Pointers From The Center Solution
● Solution #2 - Two Pointers From The Outside Solution
● Solution #3 - Compare Against Reverse Solution
Question #6b Almost Palindrome (Easy)
● Almost Palindrome Leetcode Question
● Final Code Solution Rep l
Linked Lists
Basic Algorithm - Reverse Linked List
● Code Solution Repl
Question #7 M, N Reversals (Medium)
● M, N Reversals Leetcode Question
● Code Solution Repl
Doubly Linked Lists
Question #8 Merge Multi-Level Doubly Linked List (Medium)
● Merge Multi-Level Doubly Linked List Leetcode Question
● Code Solution Repl
Question #9 Cycle Detection (Medium)
● Cycle Detection Leetcode Question
● Floyd’s Tortoise and Hare Algorithm Code Repl
● Code solution with Set Object Code Repl
Stacks
Question #10 Valid Parentheses (Easy)
● Valid Parentheses Leetcode Question
● Code Solution Repl
Question #11 Minimum Brackets To Remove To Make Valid (Medium)
● Minimum Brackets To Remove To Make Valid Leetcode Question
● Code Solution Repl
Queues
Question #12 Implement Queue With Stacks (Easy)
● Implement Queue With Stacks Leetcode Question
● Code Solution Repl
Recursion
Sorting
Question #13 Kth Largest Element (Medium)
● Kth Largest Element Leetcode Question
● Quicksort Solution Repl
● Hoare’s QuickSelect Solution Repl
Binary Search
Question #14 Start And End Of Target (Medium)
● Start And End Of Target Leetcode Question
● Code Solution Repl
Binary Trees
Question #15 Maximum Depth Of Binary Tree (Easy)
● Maximum Depth Of Binary Tree Leetcode Question
● Code Solution Repl
Question #16 Level Order Of Binary Tree (Medium)
● Level Order Of Binary Tree Leetcode Question
● Code Solution Repl
Question #17 Right Side View of Tree (Medium)
● Right Side View of Tree Leetcode Question
● BFS Solution Code Repl
● DFS Solution Code Repl
Full And Complete Binary Trees
Question #18 Number Of Nodes In Complete Tree (Medium)
● Number Of Nodes In Complete Tree Leetcode Question
● Code Solution Repl
Binary Search Trees
Question #19 Validate Binary Search Tree (Medium)
● Validate Binary Search Tree Leetcode Question
● Code Solution Repl
Heaps & Priority Queues
Max Heap/ Priority Queue
● Max Heap/ Priority Queue Code Repl
2D-Arrays
Traversals
DFS in 2D-Arrays
● DFS Code Repl
BFS in 2D-Arrays
● BFS Code Repl
Question #20 Number Of Islands (Medium)
● Number Of Islands Leetcode Question
● BFS Solution Code Repl
● DFS Solution Code Repl
Question #21 Rotting Oranges (Medium)
● Rotting Oranges Leetcode Question
● Code Solution Repl
Question #22 Walls And Gates (Medium)
● Walls And Gates Leetcode Question (Subscription Required)
● Code Solution Repl
Graphs
BFS Graph Traversal
● Adjacency List BFS Code Repl
● Adjacency Matrix BFS Code Repl
DFS Graph Traversals
● Adjacency List DFS Code Repl
● Adjacency Matrix DFS Code Repl
Question #23 Time Needed To Inform All Employees (Medium)
● Time Needed To Inform All Employees Leetcode Question
● Code Solution Repl
Question #24 Course Scheduler (Medium)
● Course Scheduler Leetcode Question
● Naive BFS Solution Code Repl
● Topological Sort Solution With Adjacency List Code Repl
● Optimal Topological Sort Solution (No Adjacency List) Code Repl
● Optimal Topological Sort Solution Modified To Return Order Code Repl
Question #25 Network Time Delay (Medium)
● Network Time Delay Leetcode Question
● Dijkstra’s Algorithm Solution Code Repl
● Bellman-Ford Solution Code Repl
Dynamic Programming
Question #26 Minimum Cost Of Climbing Stairs (Easy)
● Minimum Cost Of Climbing Stairs Leetcode Question
● Top Down Recursive Solution Code Repl
● Top Down With Memoization Solution Code Repl
● Bottom Up Iterative Solution Code Repl
● Bottom Up Optimized Solution Code Repl
Question #27 Knight Probability In Chessboard (Medium)
● Knight Probability In Chessboard Leetcode Question
● Top Down Recursive Solution Code Repl
● Top Down With Memoization Solution Code Repl
● Bottom Up Iterative Solution Code Repl
● Bottom Up Optimized Solution Code Repl
Back Tracking
Question #28 Sudoku Solver (Hard)
● Sudoku Solver Leetcode Question
● Backtracking Solution Code Repl
Additional Backtracking Problems:
Palindrome Partitioning (Medium)
● Palindrome Partitioning Leetcode Question
● Backtracking Solution Code Repl
N-Queens (Hard)
● N-Queens Leetcode Question
● Backtracking Solution Code Repl
Interface Design
Question #29 Monarchy (Medium)
● Monarchy Implementation Code Repl
Tries
Question #30 Implement Prefix Trie (Medium)
● Implement Prefix Trie Leetcode Question
● Trie Class Implementation Code Repl