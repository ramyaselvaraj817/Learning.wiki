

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