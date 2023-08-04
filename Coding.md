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

You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).

Find two lines that together with the x-axis form a container, such that the container contains the most water.

Return the maximum amount of water a container can store.

```javascript
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
Explanation: The above vertical lines are represented by array [1,8,6,2,5,4,8,3,7]. 
In this case, the max area of water (blue section) the container can contain is 49.
```
Implementation to calculate the maxArea containing water using a two-pointer approach.

```javascript
var maxArea = function(arr) {  
    let maxArea = 0; // Initialize a variable to store the maximum area containing water.
    let p1 = 0; // Initialize the first pointer at the beginning of the array.
    let p2 = arr.length - 1; // Initialize the second pointer at the end of the array.

    // Loop until the two pointers meet or cross each other.
    while (p1 < p2) {

        // Calculate the area between the two pointers by taking the minimum of the two heights
        // multiplied by the distance between the pointers.
        let area = Math.min(arr[p1], arr[p2]) * (p2 - p1);
        
        // Update maxArea if the calculated area is greater than the previous maxArea.
        maxArea = Math.max(area, maxArea)

        // Move the pointer with the smaller height towards the center.
        // If the height at p1 is less than or equal to the height at p2, move p1 to the right.
        // Otherwise, move p2 to the left.
        arr[p1] <= arr[p2] ? p1++ : p2--;
    }

    // Return the maximum area containing water.
    return maxArea;   
};
```

The code is using a two-pointer approach to find the maximum area containing water in the given array. The `p1` and `p2` pointers start at the two ends of the array and move towards each other while calculating the area at each step. The pointers keep moving towards the center until they meet or cross each other, effectively exploring all possible combinations of heights to find the maximum area.

The algorithm works based on the observation that the maximum area between two lines depends on the shorter line and the distance between the lines. By starting with the widest possible container (i.e., placing the pointers at both ends of the array) and gradually moving the pointers towards each other, the algorithm explores all possible containers and efficiently finds the maximum area containing water.

The time complexity of this algorithm is O(N) because both pointers move towards the center, examining each element at most once. This makes it an efficient solution to the problem of finding the maximum area containing water in a given array.



## Question #3 Trapping Rainwater (Hard)
### Trapping Rainwater Leetcode Question
### Brute Force Solution Code Repl

```javascript
var trap = function(heights) {
let maxWater = 0;
    
    for( let i=0; i<heights.length; i++){
        let leftP = i;
        let rightP = i;
        let maxL = 0;
        let maxR = 0;

        while(leftP >= 0 ){
            maxL = Math.max(maxL, heights[leftP])
            leftP--;
        }

        while(rightP < heights.length){
            maxR = Math.max(maxR, heights[rightP])
            rightP++;
        }
        let trap = Math.min(maxL, maxR) - heights[i]

        if(trap > 0){
            maxWater += trap;

        }
    }

    return maxWater;
};

```

The overall concept of the above code is to find the total amount of rainwater that can be trapped between bars represented by the `heights` array. The bars can be imagined as vertical structures with different heights, and the goal is to calculate the amount of water that can be held between them when it rains.

The code uses a simple algorithm to calculate the trapped water for each bar and then accumulates the total trapped water across all bars. Here's a step-by-step explanation of the concept:

1. Initialize a variable `maxWater` to keep track of the total trapped water. It starts with a value of 0.

2. Iterate through each element (bar) of the `heights` array using a `for` loop.

3. For each element (bar), consider it as a potential container for trapping water and try to find the maximum heights of bars on its left side (`maxL`) and right side (`maxR`). This is done by using two separate `while` loops and two pointer variables (`leftP` and `rightP`) to scan the array.

4. After finding the maximum heights on the left and right sides of the current element, calculate the amount of water that can be trapped at that element. This is done by finding the minimum of `maxL` and `maxR` and then subtracting the height of the current element from it. This gives the trapped water at the current element.

5. If the calculated trapped water is greater than 0 (meaning there is water trapped at this element), add it to the `maxWater` variable.

6. Move on to the next element and repeat steps 3 to 5 until all elements in the `heights` array are processed.

7. After processing all elements, the `maxWater` variable contains the total amount of trapped water.

8. Finally, return the `maxWater` value as the result of the function.

In summary, the code iterates through the array, calculates the trapped water for each bar based on the maximum heights on its left and right sides, and accumulates the total trapped water across all bars. This algorithm efficiently computes the amount of trapped rainwater between bars and provides the correct answer for the problem of trapping rainwater.


### Optimal Solution Code Repl

```javascript
var trap = function(heights) {

   let left = 0, right = heights.length - 1, totalWater = 0, maxLeft = 0, maxRight = 0;
  
  while(left < right) {
    if(heights[left] <= heights[right]) {
      if(heights[left] >= maxLeft) { 
        maxLeft = heights[left]
      } else { 
        totalWater += maxLeft - heights[left];
      }
      left++;
    } else {
      if(heights[right] >= maxRight) {
          maxRight = heights[right];
      } else {
          totalWater += maxRight - heights[right];
      }  
      right--;
    }
  }

  return totalWater;
};

```

Overall Concept:
The code is an implementation of an algorithm to calculate the total amount of trapped rainwater between bars represented by the `heights` array. It uses a two-pointer approach to efficiently find the trapped water without needing nested loops and scans the array from both ends towards the middle.

Step-by-Step Explanation:

1. `var trap = function(heights) {`
   - This line defines a function named `trap` that takes an array `heights` as its input parameter.

2. `let left = 0, right = heights.length - 1, totalWater = 0, maxLeft = 0, maxRight = 0;`
   - Initializes several variables to manage the two-pointer approach and keep track of the trapped water:
     - `left`: A pointer to the leftmost element (index 0) of the `heights` array.
     - `right`: A pointer to the rightmost element (index `heights.length - 1`) of the `heights` array.
     - `totalWater`: A variable to keep track of the total trapped water. It starts with a value of 0.
     - `maxLeft`: A variable to store the maximum height seen on the left side. It starts with a value of 0.
     - `maxRight`: A variable to store the maximum height seen on the right side. It starts with a value of 0.

3. `while (left < right) {`
   - This is the beginning of a `while` loop that continues until the `left` pointer is less than the `right` pointer. It means we are moving from both ends of the array towards the middle.

4. `if (heights[left] <= heights[right]) {`
   - This `if` condition checks if the height at the `left` pointer is less than or equal to the height at the `right` pointer. This condition determines which bar to calculate the trapped water for.

5. `if (heights[left] >= maxLeft) {`
   - Inside the first `if` block, this `if` condition checks if the current `left` height is greater than or equal to `maxLeft`.

6. `maxLeft = heights[left];`
   - If the current `left` height is greater than or equal to `maxLeft`, it updates `maxLeft` to the current `left` height. This ensures that `maxLeft` always represents the maximum height seen on the left side so far.

7. `else {`
   - If the current `left` height is smaller than `maxLeft`, it means water can be trapped at this position. So, the `else` block calculates the trapped water at the `left` bar.

8. `totalWater += maxLeft - heights[left];`
   - Calculates the trapped water at the `left` bar by adding the difference between `maxLeft` and the current `left` height to the `totalWater`.

9. `left++;`
   - After calculating the trapped water for the `left` bar, move the `left` pointer one step to the right to consider the next bar.

10. `} else {`
    - This is the beginning of the `else` block, which handles the case when the height at the `right` pointer is greater than the height at the `left` pointer.

11. `if (heights[right] >= maxRight) {`
    - Inside the `else` block, this `if` condition checks if the current `right` height is greater than or equal to `maxRight`.

12. `maxRight = heights[right];`
    - If the current `right` height is greater than or equal to `maxRight`, it updates `maxRight` to the current `right` height. This ensures that `maxRight` always represents the maximum height seen on the right side so far.

13. `else {`
    - If the current `right` height is smaller than `maxRight`, it means water can be trapped at this position. So, the `else` block calculates the trapped water at the `right` bar.

14. `totalWater += maxRight - heights[right];`
    - Calculates the trapped water at the `right` bar by adding the difference between `maxRight` and the current `right` height to the `totalWater`.

15. `right--;`
    - After calculating the trapped water for the `right` bar, move the `right` pointer one step to the left to consider the next bar.

16. `}`
    - End of the `else` block.

17. `}`
    - End of the `while` loop. The loop continues until the `left` and `right` pointers cross each other (i.e., `left >= right`).

18. `return totalWater;`
    - Finally, return the `totalWater`, which contains the calculated amount of trapped rainwater.

In summary, the code efficiently calculates the total amount of trapped rainwater between bars using a two-pointer approach. It keeps track of the maximum heights seen on both sides (left and right) and calculates the trapped water at each step based on the current bar's height and the maximum height seen on the corresponding side. The algorithm moves the pointers towards the middle until they cross each other, ensuring all bars are considered to compute the total trapped water.

## Strings
## Question #4 Backspace String Compare (Easy)
### Typed Out Strings Leetcode Question

Given two strings s and t, return true if they are equal when both are typed into empty text editors. '#' means a backspace character.

Note that after backspacing an empty text, the text will continue empty.

### Brute Force Solution Code Repl

```javascript
Example 1:

Input: s = "ab#c", t = "ad#c"
Output: true
Explanation: Both s and t become "ac".


   var backspaceCompare = function(s, t) {
    let loop =  function(str){
        let myarr = []
        for( let i=0; i<str.length; i++){
            (str[i]!== '#')? myarr.push(str[i]) :  myarr.pop()
        }
        return myarr;
    }

    let sArr = loop(s);
    let tArr = loop(t);

    let sStr = (sArr.toString()).toLowerCase();
    let tStr = (tArr.toString()).toLowerCase();

    if(sStr === tStr){
        return true
    } else{
        return false
    }
}
```

## Optimal Solution Code Repl

```javascript


var backspaceCompare = function(S, T) {
    let p1 = S.length - 1, p2 = T.length - 1;
    
    while(p1 >= 0 || p2 >= 0) {
        if(S[p1] === "#" || T[p2] === "#") {
            if(S[p1] === "#") {
                let backCount = 2;
                
                while(backCount > 0) {
                    p1--;
                    backCount--;
                    
                    if(S[p1] === "#") {
                        backCount += 2;
                    }
                }
            }
            
            if(T[p2] === "#") {
                let backCount = 2;
                
                while(backCount > 0) {
                    p2--;
                    backCount--;
                    
                    if(T[p2] === "#") {
                        backCount += 2;
                    }
                }
            }
        } else {
            if(S[p1] !== T[p2]) {
                return false;
            } else {
                p1--;
                p2--;
            }
        }
    }
    
    return true;
};

```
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