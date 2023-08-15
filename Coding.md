## Arrays

## 1. Google Interview Question Two Sum (Easy)

### Two Sum Leetcode Question - https://leetcode.com/problems/two-sum/

Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

 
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
// This function finds two numbers in the `nums` array that add up to the `target`.
var twoSum = function(nums, target) {
    // Create an empty object `map` to store the elements of the array and their corresponding indices.
    let map = {};

    // Start a `for` loop to iterate through the elements of the `nums` array.
    for (let i = 0; i < nums.length; i++) {
        // Calculate the `complement`, which is the number that, when added to the current element at index `i`, will result in the `target`.
        let complement = target - nums[i];

        // Check if the `complement` is present in the `map`.
        if (nums[i] in map) {
            // If the `complement` is found in the `map`, it means we have found two numbers that add up to the `target`.
            // Return an array containing the indices of the two numbers.
            return [map[nums[i]], i];
        }

        // If the `complement` is not found in the `map`, add the current element `nums[i]` to the `map` with its index `i`.
        map[complement] = i;
    }

    // If no two numbers that add up to the `target` are found, return `null`.
    return null;
};
```

The function uses a hash map (`map`) to store the elements of the `nums` array along with their corresponding indices. It iterates through the array, calculating the complement for each element, which is the value that, when added to the current element, gives the `target`. If the complement is found in the `map`, it means we have found the two numbers whose sum is equal to the `target`, and the function returns their indices. If no such pair is found, the function returns `null`. The time complexity of this algorithm is O(n), where n is the number of elements in the `nums` array, as it iterates through the array once to find the result.

>  Time Complexity: O(n)

>  Space Complexity: O(n)

## 2. Container With Most Water (Medium) 

### https://leetcode.com/problems/container-with-most-water/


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

> Time Complexity: O(n)

> Space Complexity: O(1)


## 3. Trapping Rainwater (Hard)

### https://leetcode.com/problems/trapping-rain-water/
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

### Optimal Solution Code Repl

```javascript
// This function calculates the total amount of water that can be trapped between bars represented by `heights`.
var trap = function(heights) {
    // Initialize two pointers `left` and `right` to the start and end of the array, respectively.
    let left = 0, right = heights.length - 1;
    
    // Initialize `totalWater` to keep track of the total water trapped, and `maxLeft` and `maxRight` to keep track of the maximum height of bars to the left and right of the current pointer.
    let totalWater = 0, maxLeft = 0, maxRight = 0;
    
    // Start a while loop to iterate through the array from both ends towards the center.
    while (left < right) {
        // If the height of the bar at the left pointer is less than or equal to the height of the bar at the right pointer.
        if (heights[left] <= heights[right]) {
            // Check if the height of the bar at the left pointer is greater than or equal to the current maximum height to the left (`maxLeft`).
            if (heights[left] >= maxLeft) { 
                maxLeft = heights[left]; // Update the `maxLeft` with the new maximum height.
            } else { 
                // If the height of the bar at the left pointer is less than the current maximum height to the left, add the trapped water between the bar and `maxLeft` to the `totalWater`.
                totalWater += maxLeft - heights[left];
            }
            left++; // Move the left pointer one step to the right.
        } else {
            // If the height of the bar at the right pointer is less than the height of the bar at the left pointer.
            // Check if the height of the bar at the right pointer is greater than or equal to the current maximum height to the right (`maxRight`).
            if (heights[right] >= maxRight) {
                maxRight = heights[right]; // Update the `maxRight` with the new maximum height.
            } else {
                // If the height of the bar at the right pointer is less than the current maximum height to the right, add the trapped water between the bar and `maxRight` to the `totalWater`.
                totalWater += maxRight - heights[right];
            }
            right--; // Move the right pointer one step to the left.
        }
    }

    // After the while loop finishes, return the `totalWater` representing the total amount of trapped water.
    return totalWater;
};
```

This function uses a two-pointer approach to efficiently calculate the amount of trapped water between bars. The algorithm moves the pointers from both ends of the array towards the center while keeping track of the maximum bar heights to the left and right of each pointer. This allows the algorithm to efficiently calculate the trapped water at each position and add it to the `totalWater`. The time complexity of this algorithm is O(n), where n is the number of elements in the `heights` array.

> Time Complexity: O(n)

> Space Complexity: O(1)

## Strings
## 4. Backspace String Compare (Easy) 
### https://leetcode.com/problems/backspace-string-compare/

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
// This function compares two strings `S` and `T` after handling backspace characters ('#').
var backspaceCompare = function(S, T) {
    // Initialize two pointers `p1` and `p2` to point to the last characters in the input strings.
    let p1 = S.length - 1, p2 = T.length - 1;
    
    // Start a while loop to iterate through both strings from right to left until either of the strings is fully processed.
    while (p1 >= 0 || p2 >= 0) {
        // Check if either of the current characters is a backspace ('#').
        if (S[p1] === "#" || T[p2] === "#") {
            // Handle backspace characters for string `S`.
            if (S[p1] === "#") {
                let backCount = 2; // `backCount` keeps track of how many characters to skip (1 backspace + 1 character before the backspace).
                
                // Continue moving the pointer `p1` back and handling backspace characters until `backCount` becomes zero.
                while (backCount > 0) {
                    p1--;
                    backCount--;
                    
                    // If the current character is also a backspace, increment `backCount` by 2 to skip two backspaces.
                    if (S[p1] === "#") {
                        backCount += 2;
                    }
                }
            }
            
            // Handle backspace characters for string `T`.
            if (T[p2] === "#") {
                let backCount = 2; // `backCount` keeps track of how many characters to skip (1 backspace + 1 character before the backspace).
                
                // Continue moving the pointer `p2` back and handling backspace characters until `backCount` becomes zero.
                while (backCount > 0) {
                    p2--;
                    backCount--;
                    
                    // If the current character is also a backspace, increment `backCount` by 2 to skip two backspaces.
                    if (T[p2] === "#") {
                        backCount += 2;
                    }
                }
            }
        } else {
            // If neither of the characters is a backspace, check if the current characters at both pointers `p1` and `p2` are different.
            // If they are different, the strings are not equal, so return `false`.
            if (S[p1] !== T[p2]) {
                return false;
            } else {
                // If the current characters are the same, move both pointers `p1` and `p2` one step back.
                p1--;
                p2--;
            }
        }
    }
    
    // If the while loop finishes without returning `false`, it means the strings are equal after handling backspaces, so return `true`.
    return true;
};
```

The function uses two pointers (`p1` and `p2`) to compare characters in both strings from right to left. It handles backspace characters ('#') by skipping the appropriate characters in the respective strings and then checks if the strings are equal after backspace processing. If they are equal, the function returns `true`; otherwise, it returns `false`. The time complexity of this algorithm is O(n), where n is the total number of characters in both strings.

> Time Complexity: O(n)

> Space Complexity: O(1)

## 5. Longest Substring Without Repeating Characters (Medium)

### https://leetcode.com/problems/longest-substring-without-repeating-characters/

### Optimal Solution Code Repl

Sure, here's the JavaScript code with comments explaining each part:

```javascript
// This function calculates the length of the longest substring without repeating characters in a given string.
var lengthOfLongestSubstring = function(str) {
    // If the input string has a length of 1 or less, there can't be any repeating characters, so return the length of the string.
    if (str.length <= 1) return str.length;
    
    // Initialize variables for left boundary of the current substring, length of the longest substring found so far, and a map to store the most recent index of each character.
    let left = 0;             // Left boundary of the current substring
    let longest = 0;          // Length of the longest substring found so far
    let seen = {};            // A map to store the most recent index of each character

    // Loop through the string using the 'right' index.
    for (let right = 0; right < str.length; right++) {
        let curr = str[right];       // Get the current character at index 'right'
        let prevSeen = seen[curr];   // Check if the current character has been seen before (index of its last occurrence)

        // If the current character is repeating within the current substring (i.e., its previous occurrence is within the 'left' and 'right' boundaries),
        // update the 'left' boundary to be just after the last occurrence of the character. This ensures the new substring doesn't contain any repeating characters.
        if (prevSeen >= left) {
            left = prevSeen + 1;
        }

        // Update the 'seen' map with the current index of the character.
        seen[curr] = right;

        // Update the 'longest' variable with the maximum length between the current 'longest' value and the length of the current substring.
        // (right - left) + 1 gives the length of the current substring without repeating characters.
        longest = Math.max(longest, (right - left) + 1);
    }

    // After the loop finishes, return the length of the longest substring without repeating characters.
    return longest;
};
```

This function efficiently finds the length of the longest substring with no repeating characters using the sliding window approach and a map to keep track of the most recent index of each character seen in the string. The algorithm runs in linear time complexity O(n) since it only iterates through the input string once, making it an efficient solution.

 > The time complexity of the function is O(n), where n is the length of the input string

>  The space complexity of O(min(n, m)), where n is the length of the input string and m is the size of the character set (e.g., for ASCII characters, m is 256). In most practical cases, the space complexity is effectively O(m) since the character set size is typically constant.

## Palindromes
### 6. Valid Palindrome(Easy)
### https://leetcode.com/problems/valid-palindrome/description/

Sure! Here's the JavaScript code with comments explaining each part:

```javascript
// This function checks if a given string `s` is a palindrome (reads the same forwards and backwards).
var isPalindrome = function(s) {
    // Remove non-alphanumeric characters and convert the string to lowercase.
    s = s.replace(/[^a-zA-Z0-9]/g, "").toLowerCase();

    // Initialize two pointers `left` and `right` at the start and end of the cleaned string.
    let left = 0;
    let right = s.length - 1;

    // Start a for loop to iterate through the cleaned string.
    for (let i = 0; i <= s.length - 1; i++) {
        // Compare the characters at `left` and `right` pointers.
        if (s[left] !== s[right]) {
            // If the characters are not equal, it means the string is not a palindrome, so return false.
            return false;
        } else if (s[left] === s[right]) {
            // If the characters are equal, move the `left` pointer one step to the right and the `right` pointer one step to the left.
            left += 1;
            right -= 1;
        }
    }

    // If the for loop finishes without returning false, it means the string is a palindrome, so return true.
    return true;
};
```

The function checks if the input string is a palindrome by first removing all non-alphanumeric characters and converting it to lowercase. Then, it uses two pointers (`left` and `right`) to traverse the cleaned string from both ends towards the center. If the characters at the two pointers are not equal, the function returns `false`, indicating that the string is not a palindrome. If the characters are equal, the pointers move towards the center of the string. The function returns `true` if the entire loop finishes without finding any mismatch, indicating that the string is a palindrome.

The time complexity of this implementation is O(n), where n is the number of characters in the cleaned string after removing non-alphanumeric characters. The space complexity is also O(n) since we create a new cleaned string with non-alphanumeric characters removed.

> Time complexity - O(n)

> Space complexity -  O(n)

## 7. Almost Palindrome (Easy)

### https://leetcode.com/problems/valid-palindrome-ii/

### Given a string s, return true if the s can be palindrome after deleting at most one character from it.

```javascript
// This function checks if a substring of the string `s` from index `left` to index `right` is a valid palindrome.
let subValidPalindrome = function(s, left, right) {
    // Continue looping while the `left` pointer is less than the `right` pointer.
    while (left < right) {
        // If the characters at `left` and `right` pointers are not equal, the substring is not a valid palindrome, so return false.
        if (s[left] !== s[right]) {
            return false;
        }
        
        // Move the `left` pointer one step to the right and the `right` pointer one step to the left.
        left++;
        right--;
    }
    
    // If the while loop completes without returning false, the substring is a valid palindrome, so return true.
    return true;
};

// This function checks if a given string `s` is a valid palindrome after removing at most one character.
var validPalindrome = function(s) {
    let left = 0;                    // Initialize the `left` pointer at the beginning of the string.
    let right = s.length - 1;        // Initialize the `right` pointer at the end of the string.

    while (left < right) {
        if (s[left] !== s[right]) {
            // If the characters at `left` and `right` pointers are not equal,
            // check if removing a character from the left or right side makes the rest of the string a valid palindrome.
            return subValidPalindrome(s, left + 1, right) || 
                   subValidPalindrome(s, left, right - 1);
        }
        
        // Move the `left` pointer one step to the right and the `right` pointer one step to the left.
        left++;
        right--;
    }
    
    // If the while loop completes without returning false, the entire string is a valid palindrome, so return true.
    return true;
};
```

The `validPalindrome` function uses a two-pointer approach to check if a given string is a valid palindrome after removing at most one character. It iterates through the string from both ends towards the center. If it encounters a mismatching character, it checks whether removing a character from the left or right side would result in a valid palindrome by calling the `subValidPalindrome` function. The `subValidPalindrome` function is responsible for checking if a substring of the string is a valid palindrome. The overall time complexity of this approach is O(n), where n is the length of the input string. The space complexity is O(1) since the algorithm uses a constant amount of extra space.

## Linked Lists
### 8. Basic Algorithm - Reverse Linked List

### https://leetcode.com/problems/reverse-linked-list/description/

Given the head of a singly linked list, reverse the list, and return the reversed list.

This JavaScript code defines a function called `reverseList` that takes a singly linked list as input and reverses the order of its nodes. I'll explain the code step by step with comments:

```javascript
var reverseList = function(head) {
    // Initialize two pointers, `prev` and `current`, to reverse the list.
    let prev = null; // This will eventually become the new head of the reversed list.
    let current = head; // This starts at the original head of the list.

    // Traverse the list while the current node is not null.
    while(current) {
        // Save a reference to the next node before changing pointers.
        let next = current.next; // Store the next node in the original list.

        // Reverse the direction of the current node's next pointer.
        current.next = prev; // Change the next pointer to the previous node.

        // Move `prev` and `current` pointers one step forward.
        prev = current; // Move `prev` to the current node.
        current = next; // Move `current` to the next node in the original list.
    }

    // Once the traversal is complete, `prev` will be the new head of the reversed list.
    return prev;
};
```

Here's how the code works:

1. It starts by initializing two pointers, `prev` and `current`, to manage the reversal process. `prev` is initially set to `null` because the last node of the reversed list will not have a "next" node, and `current` is set to the original head of the list.

2. The code enters a `while` loop that iterates through the list as long as the `current` pointer is not `null`. Inside the loop:

   - It saves a reference to the next node (`next`) that comes after the `current` node in the original list.
   - Then, it updates the `next` pointer of the `current` node to point to the previous node (`prev`), effectively reversing the direction of the pointer.
   - After that, it advances the `prev` pointer to the `current` node and the `current` pointer to the next node (`next`).

3. The loop continues until the entire list has been traversed and reversed.

4. Once the traversal is complete, the `prev` pointer will be pointing to the new head of the reversed list (which was the last node in the original list), so the function returns `prev`.

The result of calling this function with the head of a linked list will be the head of the reversed linked list. The function reverses the direction of the pointers in the list nodes, effectively reversing the order of the nodes.

> Time Complexity: O(n)

> Space Complexity: O(1)

### 9. M, N Reversals (Medium)

### https://leetcode.com/problems/reverse-linked-list-ii/

This JavaScript code defines a function `reverseBetween` that reverses a portion of a linked list between positions `m` and `n`. The goal is to reverse the sublist within the main linked list while maintaining the rest of the elements in their original order.

Here's a step-by-step explanation of the code with comments:

```javascript
var reverseBetween = function(head, m, n) {
  // Initialize variables to keep track of current position and current node.
  let currentPos = 1, currentNode = head;
  // Initialize a pointer to the starting node of the sublist to be reversed.
  let start = head;

  // Traverse the list until we reach position 'm'.
  while(currentPos < m) {
    start = currentNode;  // Update the 'start' pointer to the current node.
    currentNode = currentNode.next; // Move to the next node.
    currentPos++;
  }

  // Initialize variables to create the reversed sublist.
  let newList = null, tail = currentNode;

  // Reverse the sublist between positions 'm' and 'n'.
  while(currentPos >= m && currentPos <= n) {
    const next = currentNode.next; // Store the next node.
    currentNode.next = newList;   // Update the 'next' pointer of the current node.
    newList = currentNode;        // Move the 'newList' pointer to the current node.
    currentNode = next;           // Move to the next node.
    currentPos++;
  }

  // Connect the reversed sublist back to the main list.
  start.next = newList; // Update the 'next' pointer of the node before the sublist.
  tail.next = currentNode; // Connect the end of the reversed sublist to the node after position 'n'.

  // Return the updated head of the linked list.
  if(m > 1) {
    return head; // If the sublist starts from a position other than the head, return the original head.
  } else {
    return newList; // If the sublist starts from the head, return the new head of the reversed sublist.
  }
};
```


> time complexity of the code is O(n), where n is the number of nodes in the linked list.

> the space complexity is O(1), or constant.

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