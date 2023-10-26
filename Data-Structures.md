## Array

### 1. Reverse an array

```jsx

function reverse(str) {
    if (!str || str.length < 2) {
        return str;
    }

    const backwards = [];
    const strLength = str.length - 1;

    for (let i = strLength; i >= 0; i--) {
        backwards.push(str[i]);
    }

    return backwards.join('');
}

```

```jsx
function reverse(str) {
    return str.split('').reverse().join('');
}

```

### 2. Sort & Merge Two arrays 

```jsx
function mergeSortedArrays(arr1, arr2) {
  const mergedArray = [];
  let i = 0; // Pointer for arr1
  let j = 0; // Pointer for arr2

  while (i < arr1.length && j < arr2.length) {
    if (arr1[i] < arr2[j]) {
      mergedArray.push(arr1[i]);
      i++;
    } else {
      mergedArray.push(arr2[j]);
      j++;
    }
  }

  // Add remaining elements from arr1
  while (i < arr1.length) {
    mergedArray.push(arr1[i]);
    i++;
  }

  // Add remaining elements from arr2
  while (j < arr2.length) {
    mergedArray.push(arr2[j]);
    j++;
  }

  return mergedArray;
}

const sortedArray1 = [2, 5, 7, 9];
const sortedArray2 = [1, 3, 6, 8];

const mergedArray = mergeSortedArrays(sortedArray1, sortedArray2);
console.log(mergedArray); // Output: [1, 2, 3, 5, 6, 7, 8, 9]


```

### 3. Two sum

```jsx

function twoSum(nums, target) {
    const numIndices = {};

    for (let i = 0; i < nums.length; i++) {
        const complement = target - nums[i];

        if (numIndices[complement] !== undefined) {
            return [numIndices[complement], i];
        }

        numIndices[nums[i]] = i;
    }

    // If no solution is found, return an empty array or null to indicate that no solution exists.
    return [];
}

const nums = [2, 7, 11, 15];
const target = 9;

const result = twoSum(nums, target);
console.log(result); // Output: [0, 1]


```

### 4. Maximum SubArray

Given an integer array nums, find the subarray with the largest sum, and return its sum.

```jsx
function maxSubArray(nums) {
    let maxSum = nums[0]; // Initialize the maximum sum to the first element
    let currentSum = nums[0]; // Initialize the current sum to the first element

    for (let i = 1; i < nums.length; i++) {
        // Calculate the maximum between the current element and the current element + currentSum
        currentSum = Math.max(nums[i], currentSum + nums[i]);
        
        // Update maxSum if the currentSum is greater
        maxSum = Math.max(maxSum, currentSum);
    }

    return maxSum;
}

const nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4];
const maxSubarraySum = maxSubArray(nums);
console.log(maxSubarraySum); // Output: 6 (Subarray [4, -1, 2, 1] has the largest sum)



```

### 5. Move Zeroes

```jsx
function moveZeroes(nums) {
    let nonZeroPointer = 0;

    for (let i = 0; i < nums.length; i++) {
        if (nums[i] !== 0) {
            // Swap the non-zero element with the element at the nonZeroPointer
            [nums[i], nums[nonZeroPointer]] = [nums[nonZeroPointer], nums[i]];
            nonZeroPointer++;
        }
    }
}

const nums = [0, 1, 0, 3, 12];
moveZeroes(nums);
console.log(nums); // Output: [1, 3, 12, 0, 0]

```

### 6. Contains Duplicate

```jsx
function containsDuplicate(nums) {
    const numSet = new Set();

    for (const num of nums) {
        if (numSet.has(num)) {
            return true; // Found a duplicate
        }
        numSet.add(num); // Add the number to the Set
    }

    return false; // No duplicates found
}

const nums1 = [1, 2, 3, 1];
const nums2 = [1, 2, 3, 4];

console.log(containsDuplicate(nums1)); // Output: true (contains duplicates)
console.log(containsDuplicate(nums2)); // Output: false (no duplicates)
```

### 7.  Rotate Array

Given an integer array nums, rotate the array to the right by k steps, where k is non-negative.


To rotate an integer array to the right by k steps, you can use a combination of array manipulation techniques. Here's a JavaScript code example that accomplishes this:

```javascript
function rotate(nums, k) {
    const n = nums.length;
    k %= n; // In case k is greater than the array length, find the effective rotation amount.

    // Reverse the entire array
    reverse(nums, 0, n - 1);
    
    // Reverse the first k elements
    reverse(nums, 0, k - 1);
    
    // Reverse the remaining elements
    reverse(nums, k, n - 1);
}

function reverse(nums, start, end) {
    while (start < end) {
        // Swap elements at start and end indices
        [nums[start], nums[end]] = [nums[end], nums[start]];
        start++;
        end--;
    }
}

const nums = [1, 2, 3, 4, 5, 6, 7];
const k = 3;
rotate(nums, k);
console.log(nums); // Output: [5, 6, 7, 1, 2, 3, 4]
```
### 8. Find longest word in a sentence

```jsx
function findLongestWord(str) {
    // Split the string into an array of words
    const words = str.split(' ');

    // Initialize a variable to store the longest word
    let longestWord = '';

    // Iterate through the words
    for (const word of words) {
        // Remove non-alphanumeric characters for more accurate word length
        const cleanedWord = word.replace(/[^a-zA-Z0-9]/g, '');
        
        if (cleanedWord.length > longestWord.length) {
            longestWord = cleanedWord;
        }
    }

    return longestWord;
}

const text = "The quick brown fox jumped over the lazy dog";
const longest = findLongestWord(text);
console.log(longest); // Output: "jumped"

```

### 9. Flatten Array

```jsx
function flattenToDepth(arr, depth) {
  if (depth === 1) {
    return arr.reduce((acc, val) => acc.concat(val), []);
  } else {
    return arr.reduce((acc, val) => {
      if (Array.isArray(val)) {
        return acc.concat(flattenToDepth(val, depth - 1));
      } else {
        return acc.concat(val);
      }
    }, []);
  }
}

// Example usage:
const multiDimArray = [1, [2, [3, 4], 5], [6, [7, [8]], 9]];
const depth = 2;
const flattenedArray = flattenToDepth(multiDimArray, depth);
console.log(flattenedArray); // Output: [1, 2, 3, 4, 5, 6, 7, [8], 9]
```

### 10. Int to Roman

```jsx
function intToRoman(num) {
  const romanNumerals = [
    { value: 1000, symbol: 'M' },
    { value: 900, symbol: 'CM' },
    { value: 500, symbol: 'D' },
    { value: 400, symbol: 'CD' },
    { value: 100, symbol: 'C' },
    { value: 90, symbol: 'XC' },
    { value: 50, symbol: 'L' },
    { value: 40, symbol: 'XL' },
    { value: 10, symbol: 'X' },
    { value: 9, symbol: 'IX' },
    { value: 5, symbol: 'V' },
    { value: 4, symbol: 'IV' },
    { value: 1, symbol: 'I' },
  ];

  return romanNumerals.reduce((result, numeral) => {
    while (num >= numeral.value) {
      result += numeral.symbol;
      num -= numeral.value;
    }
    return result;
  }, '');
}

// Example usage:
console.log(intToRoman(354)); // Output: "CCCLIV"
console.log(intToRoman(1987)); // Output: "MCMLXXXVII"


```
## HashMap

### 1.  First Recurring character in an array

```jsx
function findFirstRecurringChar(arr) {
    const charMap = {}; // Initialize an empty object to store encountered characters

    for (const item of arr) {
        if (charMap[item]) {
            return item; // If the character is already in the charMap, it's the first recurring character
        }
        charMap[item] = true; // Otherwise, mark it as encountered by adding it to the charMap
    }

    return null; // If no recurring characters are found, return null
}

const characters = ['A', 'B', 'C', 'B', 'A'];
const firstRecurringChar = findFirstRecurringChar(characters);
console.log(firstRecurringChar); // Output: 'B'
```

## LinkedList

### 1. Reverse singly linked List

```jsx

class ListNode {
    constructor(val) {
        this.val = val;
        this.next = null;
    }
}

function reverseLinkedList(head) {
    let prev = null;
    let current = head;

    while (current !== null) {
        const nextNode = current.next;
        current.next = prev;
        prev = current;
        current = nextNode;
    }

    return prev;
}

// Helper function to display the reversed linked list
function displayLinkedList(head) {
    let current = head;
    while (current !== null) {
        console.log(current.val);
        current = current.next;
    }
}

// Create a sample linked list
const node1 = new ListNode(1);
const node2 = new ListNode(2);
const node3 = new ListNode(3);
node1.next = node2;
node2.next = node3;

console.log("Original Linked List:");
displayLinkedList(node1);

// Reverse the linked list
const reversedList = reverseLinkedList(node1);

console.log("Reversed Linked List:");
displayLinkedList(reversedList);


```

### 2. Detect a cycle

```jsx

class ListNode {
    constructor(val) {
        this.val = val;
        this.next = null;
    }
}

function hasCycle(head) {
    if (!head || !head.next) {
        return false; // No cycle if there are less than 2 nodes
    }

    let slow = head;
    let fast = head;

    while (fast && fast.next) {
        slow = slow.next;      // Move the slow pointer by one step
        fast = fast.next.next; // Move the fast pointer by two steps

        if (slow === fast) {
            return true; // If the two pointers meet, there is a cycle
        }
    }

    return false; // If fast reaches the end, there is no cycle
}

// Create a sample linked list with a cycle
const node1 = new ListNode(3);
const node2 = new ListNode(2);
const node3 = new ListNode(0);
const node4 = new ListNode(-4);
node1.next = node2;
node2.next = node3;
node3.next = node4;
node4.next = node2; // Create a cycle

const hasCycleResult = hasCycle(node1);
console.log(hasCycleResult); // Output: true (a cycle is detected)


```

### 3. Find middle of LinkedList

```jsx

class ListNode {
    constructor(val) {
        this.val = val;
        this.next = null;
    }
}

function findMiddle(head) {
    if (!head) {
        return null; // Return null for an empty list
    }

    let slow= head;
    let fast= head;

    while (fast && fast.next) {
        slow= slow.next;      // Move the slow by one step
        fast= fast.next.next;         // Move the fast by two steps
    }

    return slow; // The tortoise will be at the middle when the hare reaches the end
}

// Create a sample linked list
const node1 = new ListNode(1);
const node2 = new ListNode(2);
const node3 = new ListNode(3);
const node4 = new ListNode(4);
const node5 = new ListNode(5);
node1.next = node2;
node2.next = node3;
node3.next = node4;
node4.next = node5;

const middleNode = findMiddle(node1);
console.log(middleNode.val); // Output: 3 (the middle element)


```

### 4. Merge two sorted linkedlist

```jsx

class ListNode {
    constructor(val) {
        this.val = val;
        this.next = null;
    }
}

function mergeTwoSortedLists(l1, l2) {
    const dummyHead = new ListNode(-1); // Create a dummy head to simplify code
    let current = dummyHead;

    while (l1 !== null && l2 !== null) {
        if (l1.val < l2.val) {
            current.next = l1;
            l1 = l1.next;
        } else {
            current.next = l2;
            l2 = l2.next;
        }
        current = current.next;
    }

    // If one of the lists is exhausted, link the rest of the other list
    if (l1 !== null) {
        current.next = l1;
    }
    if (l2 !== null) {
        current.next = l2;
    }

    return dummyHead.next; // Return the merged list (skip the dummy head)
}

// Create two sorted linked lists
const list1 = new ListNode(1);
list1.next = new ListNode(2);
list1.next.next = new ListNode(4);

const list2 = new ListNode(1);
list2.next = new ListNode(3);
list2.next.next = new ListNode(5);

const mergedList = mergeTwoSortedLists(list1, list2);

// Function to display the merged linked list
function displayLinkedList(head) {
    let current = head;
    while (current !== null) {
        console.log(current.val);
        current = current.next;
    }
}

console.log("Merged Linked List:");
displayLinkedList(mergedList);


```

### Reverse Doubly linked List

```jsx

class DoublyListNode {
    constructor(val) {
        this.val = val;
        this.next = null;
        this.prev = null;
    }
}

class DoublyLinkedList {
    constructor() {
        this.head = null;
        this.tail = null;
    }

    // Other methods for inserting nodes, etc. (not shown here)

    // Reverse the doubly linked list
    reverse() {
        let current = this.head; // Initialize a pointer at the current head node
        while (current) {
            // Swap the next and prev pointers of the current node
            const temp = current.next;
            current.next = current.prev;
            current.prev = temp;

            if (!temp) {
                // Update the head as the tail when we reach the end
                this.tail = this.head;
                this.head = current;
            }

            current = temp; // Move to the next node in the original direction
        }
    }
}

// Example usage:
const doublyLinkedList = new DoublyLinkedList();
doublyLinkedList.append(1);
doublyLinkedList.append(2);
doublyLinkedList.append(3);

console.log("Original Doubly Linked List:");
console.log(doublyLinkedList.toArray());

doublyLinkedList.reverse();

console.log("Reversed Doubly Linked List:");
console.log(doublyLinkedList.toArray());


```

## Stack and Queues

### 1. Valid Parantheses

```jsx
function isValidParentheses(s) {
    const stack = [];
    const parenthesesMap = {
        '(': ')',
        '[': ']',
        '{': '}'
    };

    for (let char of s) {
        if (parenthesesMap[char]) {
            // If it's an opening parenthesis, push it onto the stack
            stack.push(char);
        } else {
            // If it's a closing parenthesis
            if (stack.length === 0) {
                // If the stack is empty, it's invalid
                return false;
            }

            const lastOpenParenthesis = stack.pop();
            if (parenthesesMap[lastOpenParenthesis] !== char) {
                // If the last opening parenthesis doesn't match the current closing one, it's invalid
                return false;
            }
        }
    }

    // If the stack is empty at the end, it's valid
    return stack.length === 0;
}

// Test cases
console.log(isValidParentheses("()")); // true
console.log(isValidParentheses("()[]{}")); // true
console.log(isValidParentheses("(]")); // false
console.log(isValidParentheses("([)]")); // false
console.log(isValidParentheses("{[]}")); // true


```

### 2. Stack using Queue and queue using stacks

### Implementing a Queue Using Stacks

A queue is a data structure with two main operations: `enqueue` (adding an element to the end) and `dequeue` (removing an element from the front). You can implement a queue using two stacks. One stack, `stack1`, is used for enqueueing elements, and the other stack, `stack2`, is used for dequeueing elements.

Here's the implementation:

```javascript
class QueueUsingStacks {
    constructor() {
        this.stack1 = [];
        this.stack2 = [];
    }

    enqueue(x) {
        // Simply push the element onto stack1
        this.stack1.push(x);
    }

    dequeue() {
        // If stack2 is empty, transfer elements from stack1 to stack2 in reverse order
        if (this.stack2.length === 0) {
            while (this.stack1.length > 0) {
                this.stack2.push(this.stack1.pop());
            }
        }
        
        // Pop the front element from stack2
        return this.stack2.pop();
    }

    isEmpty() {
        return this.stack1.length === 0 && this.stack2.length === 0;
    }
}
```

**Explanation:**
- In this implementation, the `enqueue` operation is straightforward. You simply push the element onto `stack1`.

- For the `dequeue` operation, you need to ensure that the front element is at the top of `stack2` to simulate the behavior of a queue. If `stack2` is empty, you transfer elements from `stack1` to `stack2` to reverse their order.

- The `isEmpty` method checks if both `stack1` and `stack2` are empty, indicating that the queue is empty.

### Implementing Stacks Using a Queue

A stack is a data structure with two main operations: `push` (adding an element to the top) and `pop` (removing an element from the top). You can implement a stack using a single queue. Here's the implementation:

```javascript
class StackUsingQueue {
    constructor() {
        this.queue = [];
    }

    push(x) {
        // Get the current size of the queue (the number of elements)
        const size = this.queue.length;

        // Add the new element to the queue
        this.queue.push(x);

        // Rotate the elements to make the new element at the front
        for (let i = 0; i < size; i++) {
            this.queue.push(this.queue.shift());
        }
    }

    pop() {
        return this.queue.shift();
    }

    isEmpty() {
        return this.queue.length === 0;
    }
}
```

**Explanation:**
- In this implementation, the `push` operation is implemented by first getting the current size of the queue (the number of elements), then adding the new element to the queue. After that, we rotate the elements in the queue by shifting them repeatedly until the new element becomes the front element.

- The `pop` operation simply dequeues the front element from the queue.

- The `isEmpty` method checks if the queue is empty.

### 3. Trapping Rain water

```jsx

function trap(height) {
    if (height.length < 3) return 0; // Not enough bars to trap water

    let leftMax = 0; // Initialize the maximum height on the left side
    let rightMax = 0; // Initialize the maximum height on the right side
    let left = 0; // Initialize the left pointer
    let right = height.length - 1; // Initialize the right pointer
    let trappedWater = 0; // Initialize the total trapped water

    while (left < right) {
        leftMax = Math.max(leftMax, height[left]);
        rightMax = Math.max(rightMax, height[right]);

        if (leftMax < rightMax) {
            // Water trapped at the left pointer depends on leftMax
            trappedWater += leftMax - height[left];
            left++;
        } else {
            // Water trapped at the right pointer depends on rightMax
            trappedWater += rightMax - height[right];
            right--;
        }
    }

    return trappedWater;
}




```

## Binary Search Tree

### finding a node with a specific value in a Binary Search Tree (BST)

**Finding a Node in a BST:**

```javascript
class TreeNode {
  constructor(value) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}

function findNode(root, target) {
  if (!root) {
    return null;
  }

  if (root.value === target) {
    return root;
  } else if (root.value > target) {
    return findNode(root.left, target);
  } else {
    return findNode(root.right, target);
  }
}

// Example usage:
const root = new TreeNode(10);
root.left = new TreeNode(5);
root.right = new TreeNode(15);
root.left.left = new TreeNode(3);
root.left.right = new TreeNode(7);

const targetValue = 7;
const foundNode = findNode(root, targetValue);

if (foundNode) {
  console.log(`Found node with value ${targetValue}: ${foundNode.value}`);
} else {
  console.log(`Node with value ${targetValue} not found.`);
}
```

The time complexity of the `findNode` function is O(h), where "h" is the height of the BST. In a balanced BST, the average time complexity is O(log n), where "n" is the number of nodes. In the worst case (highly unbalanced tree), it can be O(n).

## **Finding a Value Matching Its Index in a Sorted Array:**

```javascript
function findMatchingIndex(arr) {
  let left = 0;
  let right = arr.length - 1;

  while (left <= right) {
    const mid = Math.floor((left + right) / 2);
    if (arr[mid] === mid) {
      return mid;
    } else if (arr[mid] > mid) {
      right = mid - 1;
    } else {
      left = mid + 1;
    }
  }

  return -1; // No matching index found
}

// Example usage:
const sortedArray = [-10, -5, 2, 3, 7, 9, 12, 30];
const result = findMatchingIndex(sortedArray);
console.log(`Matching index: ${result}`);

The time complexity of the `findMatchingIndex` function is O(log n), where "n" is the length of the sorted array.
```

## Goldman sachs

### 1. Given a string, find its first non-repeating character
```jsx

function solution (input) {
    var obj = {};
    for (let i = 0; i < input.length; i++) {
        if (obj.hasOwnProperty(input[i])) {
            obj[input[i]] += 1;
        } else {
            obj[input[i]] = 1;
        }
    }
    for (let i = 0; i < input.length; i++) {
        if (obj[input[i]] === 1) {
            return input[i];
        }
    }
}



```

### 2. Egg Dropping Puzzle

```jsx

 /* Function to get minimum number of  trials needed in worst case with n  eggs and k floors */

    function eggDrop(n,k)
    {
     
        // If there are no floors, then 
        // no trials needed. OR if there 
        // is one floor, one trial needed. 

        if (k == 1 || k == 0)
            return k; 
         
        // We need k trials for one egg 
        // and k floors 

        if (n == 1)
            return k; 
         
        let min = Number.MAX_VALUE;
        let x, res; 
         
        // Consider all droppings from 
        // 1st floor to kth floor and 
        // return the minimum of these 
        // values plus 1.

        for (x = 1; x <= k; x++)
        {
            res = Math.max(eggDrop(n - 1, x - 1), 
                           eggDrop(n, k - x)); 
            if (res < min)
                min = res;
        }
        return min + 1;
    }

```
### 3. Check if two arrays are equal or not

```jsx

function areEqual(arr1, arr2)
    {
        let N = arr1.length;
        let M = arr2.length;
 
        // If lengths of array are not equal means
        // array are not equal
        if (N != M)
            return false;
 
        // Sort both arrays
        arr1.sort();
        arr2.sort();
 
        // Linearly compare elements
        for (let i = 0; i < N; i++)
            if (arr1[i] != arr2[i])
                return false;
 
        // If all elements were same.
        return true;
    }

```

### 4. Reverse words in given string

```jsx
function reverseWords(str) {
  // Split the string into words using spaces as the delimiter
  const words = str.split(' ');

  // Reverse the order of the words
  const reversedWords = words.reverse();

  // Join the reversed words back into a string
  const reversedString = reversedWords.join(' ');

  return reversedString;
}

const input = "Hello World";
const reversed = reverseWords(input);
console.log(reversed); // Output: "World Hello"

```

### 5. 
1. First repeating character in a string
2. unique paths - Dynamic programming
3. House robber leetcode


* [Given a string, find its first non-repeating character](http://www.geeksforgeeks.org/given-a-string-find-its-first-non-repeating-character/)
* [Dynamic Programming | Set 11 (Egg Dropping Puzzle)](http://www.geeksforgeeks.org/dynamic-programming-set-11-egg-dropping-puzzle/)
* [Check if two arrays are equal or not](http://www.geeksforgeeks.org/check-if-two-arrays-are-equal-or-not/)
* [Sort an array in wave form](http://www.geeksforgeeks.org/sort-array-wave-form-2/)
* [Ugly Numbers](http://www.geeksforgeeks.org/ugly-numbers/)
* [Reverse words in a given string](http://www.geeksforgeeks.org/reverse-words-in-a-given-string/)
* [Find Excel column name from a given column number](http://www.geeksforgeeks.org/find-excel-column-name-given-number/)
* [Given only a pointer/reference to a node to be deleted in a singly linked list, how do you delete it?](http://www.geeksforgeeks.org/given-only-a-pointer-to-a-node-to-be-deleted-in-a-singly-linked-list-how-do-you-delete-it/)
* [How to determine if a binary tree is height-balanced?](http://www.geeksforgeeks.org/how-to-determine-if-a-binary-tree-is-balanced/)
* [Write a function to get the intersection point of two Linked Lists.](http://www.geeksforgeeks.org/write-a-function-to-get-the-intersection-point-of-two-linked-lists/)
* [Implement Queue using Stacks](http://www.geeksforgeeks.org/queue-using-stacks/)
* [Merge Sort](http://www.geeksforgeeks.org/merge-sort/)
* [Queue | Set 1 (Introduction and Array Implementation)](http://www.geeksforgeeks.org/queue-set-1introduction-and-array-implementation/)
* [QuickSort](http://www.geeksforgeeks.org/quick-sort/)
* [Flattening a Linked List](http://www.geeksforgeeks.org/flattening-a-linked-list/)

https://leetcode.com/discuss/interview-question/3060829/Goldman-Sachs-Imp-Questions/1763364

https://practice.geeksforgeeks.org/explore?page=1&company[]=Goldman%20Sachs&sortBy=submissions














Interview Kickstart

* You have a sorted array arr[] of distinct integers. Arrange the elements into a sequence such that arr[1] >= arr[2] <= arr[3] >= arr[4] <= arr[5]..
* Find the contiguous subarray within an array, A of length N, which has the largest sum.
* What is a linked list, and what are its types? 
* Can doubly-linked be implemented using a single pointer variable in every node? 
* Given a list of nonnegative integers, arrange them such that they form the largest number. For example:  Given [3, 30, 34, 5, 9], the largest formed number is 9534330.
* How will you implement a queue using a stack? 
* Can you check if a given Binary Tree is BST or not? 
* Given a positive integer n and a string s consisting only of letters D or I, you have to find any permutation of the first n positive integer that satisfies the given input string. D means the next number is smaller, while I means the next number is greater. Note that the length of given string s will always equal to n - 1, and the solution should be in linear time and space. 
* Which data structures are used for the BFS and DFS of a graph?
* What are Infix, prefix, Postfix notations?
* Given an array, find the pivot/position where the left sum of the array is equal to the right sum.
* Given an array, find the minimum length sub-array with a given sum.