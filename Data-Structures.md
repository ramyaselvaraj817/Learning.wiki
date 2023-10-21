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

### 7. 