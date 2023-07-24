

1. **`concat()`**
   - Description: Joins two or more arrays and returns a new array.
   - Example:
     ```javascript
     const array1 = [1, 2, 3];
     const array2 = [4, 5, 6];
     const combinedArray = array1.concat(array2);
     // Output: [1, 2, 3, 4, 5, 6]
     ```

2. **`filter()`**
   - Description: Creates a new array with elements that pass the provided test function.
   - Example:
     ```javascript
     const numbers = [1, 2, 3, 4, 5];
     const evenNumbers = numbers.filter(num => num % 2 === 0);
     // Output: [2, 4]
     ```

3. **`find()`**
   - Description: Returns the first element in the array that satisfies the provided test function, or `undefined` if no element is found.
   - Example:
     ```javascript
     const numbers = [1, 2, 3, 4, 5];
     const foundNumber = numbers.find(num => num > 3);
     // Output: 4
     ```

4. **`forEach()`**
   - Description: Executes a provided function once for each array element.
   - Example:
     ```javascript
     const fruits = ['apple', 'banana', 'orange'];
     fruits.forEach(fruit => console.log(fruit));
     // Output: "apple", "banana", "orange"
     ```

5. **`includes()`**
   - Description: Determines whether an array includes a certain value, returning `true` or `false`.
   - Example:
     ```javascript
     const numbers = [1, 2, 3, 4, 5];
     console.log(numbers.includes(3)); // Output: true
     console.log(numbers.includes(6)); // Output: false
     ```

6. **`indexOf()`**
   - Description: Returns the first index at which a given element is found in the array, or `-1` if not found.
   - Example:
     ```javascript
     const numbers = [1, 2, 3, 4, 5];
     console.log(numbers.indexOf(3)); // Output: 2
     console.log(numbers.indexOf(6)); // Output: -1
     ```

7. **`join()`**
   - Description: Joins all elements of an array into a string using a specified separator.
   - Example:
     ```javascript
     const fruits = ['apple', 'banana', 'orange'];
     const fruitString = fruits.join(', ');
     // Output: "apple, banana, orange"
     ```

8. **`map()`**
   - Description: Creates a new array with the results of calling a provided function on every element in the array.
   - Example:
     ```javascript
     const numbers = [1, 2, 3, 4, 5];
     const doubledNumbers = numbers.map(num => num * 2);
     // Output: [2, 4, 6, 8, 10]
     ```

9. **`pop()`**
   - Description: Removes the last element from an array and returns that element.
   - Example:
     ```javascript
     const numbers = [1, 2, 3, 4, 5];
     const poppedNumber = numbers.pop();
     // Output: [1, 2, 3, 4], poppedNumber: 5
     ```

10. **`push()`**
    - Description: Adds one or more elements to the end of an array and returns the new length of the array.
    - Example:
      ```javascript
      const numbers = [1, 2, 3, 4];
      const newLength = numbers.push(5, 6);
      // Output: [1, 2, 3, 4, 5, 6], newLength: 6
      ```

11. **`reduce()`**
    - Description: Applies a function to each element of the array to reduce it to a single value (from left to right).
    - Example:
      ```javascript
      const numbers = [1, 2, 3, 4, 5];
      const sum = numbers.reduce((acc, curr) => acc + curr, 0);
      // Output: 15
      ```

12. **`reverse()`**
    - Description: Reverses the order of the elements in the array.
    - Example:
      ```javascript
      const fruits = ['apple', 'banana', 'orange'];
      const reversedFruits = fruits.reverse();
      // Output: ["orange", "banana", "apple"]
      ```

13. **`shift()`**
    - Description: Removes the first element from an array and returns that element.
    - Example:
      ```javascript
      const fruits = ['apple', 'banana', 'orange'];
      const shiftedFruit = fruits.shift();
      // Output: ["banana", "orange"], shiftedFruit: "apple"
      ```

14. **`slice()`**
    - Description: Extracts a section of an array and returns a new array without modifying the original array.
    - Example:
      ```javascript
      const numbers = [1, 2, 3, 4, 5];
      const slicedNumbers = numbers.slice(1, 4);
      // Output: [2, 3, 4], numbers: [1, 2, 3, 4, 5]
      ```

15. **`some()`**
    - Description: Checks if at least one element in the array satisfies the provided test function and returns `true` or `false`.
    - Example:
      ```javascript
      const numbers = [1, 2, 3, 4, 5];
      const hasEvenNumber = numbers.some(num => num % 2 === 0);
      // Output: true

16. **`copyWithin()`**
   - Description: Copies a sequence of elements within an array to another location in the same array, overwriting existing values.
   - Example:
     ```javascript
     const fruits = ['apple', 'banana', 'orange', 'grape', 'kiwi'];
     fruits.copyWithin(2, 0, 2);
     // Output: ['apple', 'banana', 'apple', 'banana', 'kiwi']
     ```

17. **`entries()`**
   - Description: Returns a new Array Iterator object that contains the key-value pairs for each index in the array.
   - Example:
     ```javascript
     const fruits = ['apple', 'banana', 'orange'];
     const iterator = fruits.entries();
     for (const [index, value] of iterator) {
       console.log(index, value);
     }
     // Output: 0 apple, 1 banana, 2 orange
     ```

18. **`every()`**
   - Description: Tests whether all elements in the array pass the provided test function, returning `true` or `false`.
   - Example:
     ```javascript
     const numbers = [2, 4, 6, 8, 10];
     const allEven = numbers.every(num => num % 2 === 0);
     // Output: true
     ```

19. **`fill()`**
   - Description: Fills all elements of an array with a static value, optionally specifying start and end positions.
   - Example:
     ```javascript
     const numbers = [1, 2, 3, 4, 5];
     numbers.fill(0, 1, 3);
     // Output: [1, 0, 0, 4, 5]
     ```

20. **`findIndex()`**
   - Description: Returns the index of the first element in the array that satisfies the provided test function, or `-1` if no element is found.
   - Example:
     ```javascript
     const numbers = [1, 2, 3, 4, 5];
     const foundIndex = numbers.findIndex(num => num > 3);
     // Output: 3 (index of the element 4)
     ```

21. **`flat()`**
   - Description: Creates a new array with all sub-array elements concatenated recursively up to the specified depth.
   - Example:
     ```javascript
     const nestedArray = [1, [2, [3, [4]]]];
     const flatArray = nestedArray.flat(Infinity);
     // Output: [1, 2, 3, 4]
     ```

22. **`flatMap()`**
    - Description: Maps each element using a mapping function, then flattens the result into a new array.
    - Example:
      ```javascript
      const numbers = [1, 2, 3];
      const mappedAndFlattened = numbers.flatMap(num => [num * 2, num * 3]);
      // Output: [2, 3, 4, 6, 6, 9]
      ```

23. **`lastIndexOf()`**
    - Description: Returns the last index at which a given element is found in the array, or `-1` if not found.
    - Example:
      ```javascript
      const numbers = [1, 2, 3, 4, 2];
      console.log(numbers.lastIndexOf(2)); // Output: 4 (last index of 2)
      ```

24. **`reduceRight()`**
    - Description: Similar to `reduce()`, but it processes the elements of the array from right to left.
    - Example:
      ```javascript
      const numbers = [1, 2, 3, 4, 5];
      const concatenatedString = numbers.reduceRight((accumulator, currentValue) => accumulator + currentValue, '');
      // Output: "54321"
      ```

25. **`splice()`**
    - Description: Adds or removes elements from an array at a specified index, modifying the original array.
    - Example:
      ```javascript
      const numbers = [1, 2, 3, 4, 5];
      const removedElements = numbers.splice(2, 2, 6, 7);
      // Output: [1, 2, 6, 7, 5], removedElements = [3, 4]
      ```

26. **`toLocaleString()`**
    - Description: Returns a string representing the elements of an array, formatted as a localized string based on the given locale and options.
    - Example:
      ```javascript
      const numbers = [1234.56, 7890.12];
      const formattedNumbers = numbers.toLocaleString('en-US');
      // Output: "1,234.56,7,890.12"
      ```

27. **`toString()`**
    - Description: Returns a string representing the array and its elements, separated by commas.
    - Example:
      ```javascript
      const fruits = ['apple', 'banana', 'orange'];
      const fruitsString = fruits.toString();
      // Output: "apple,banana,orange"
      ```

28. **`unshift()`**
    - Description: Adds one or more elements to the beginning of an array and returns the new length of the array.
    - Example:
      ```javascript
      const numbers = [2, 3, 4];
      const newLength = numbers.unshift(1);
      // Output: [1, 2, 3, 4], newLength = 4
      ```

These are all the available array methods in JavaScript. Understanding these methods and when to use them is crucial for effective array manipulation and data processing in JavaScript.