## Javascript Types

In JavaScript, there are several types that represent different categories of data. JavaScript is a dynamically typed language, which means variables can hold values of different types at different times during the execution of a program. Here are the main types in JavaScript:

1. **Primitive Types:**
   - Number: Represents numeric values, including integers and floating-point numbers.
   - String: Represents textual data, enclosed in single or double quotes.
   - Boolean: Represents a logical value, either `true` or `false`.
   - Null: Represents the intentional absence of any value.
   - Undefined: Represents an uninitialized or missing value.
   - Symbol: Represents a unique, immutable value that is often used as an identifier for object properties.

2. **Object Type:**
   - Object: Represents a collection of key-value pairs and is the most complex data type in JavaScript. Objects can contain properties and methods.

3. **Function Type:**
   - Function: Represents a reusable block of code that can be invoked and perform actions.

4. **Other Types:**
   - BigInt: Represents whole numbers larger than the range supported by the Number type (added in ECMAScript 2020).
   - Array: A special type of object that represents a list-like collection of elements.
   - Date: Represents date and time values.
   - RegExp: Represents regular expressions for pattern matching.

JavaScript's flexible and dynamic typing allows developers to write code more freely and with less type-related constraints. This flexibility can be advantageous for quick prototyping and development but requires careful handling to avoid unexpected type-related issues during runtime.


## Basics of JavaScript:

1. **Introduction to JavaScript:**
   JavaScript is a high-level, interpreted language that runs in web browsers, allowing you to add interactivity and dynamic elements to web pages. It was created by Brendan Eich in 1995 and is an essential component of modern web development.

2. **Variables and Data Types:**
   In JavaScript, you declare variables to store data. There are several data types:
   - Numbers: Represents numeric values (e.g., 5, 3.14).
   - Strings: Represents textual data (e.g., "Hello, World!").
   - Booleans: Represents true or false values.
   - Undefined: Represents the absence of a value (e.g., uninitialized variables).
   - Null: Represents the intentional absence of a value.
   - Objects: Represents complex data structures.
   - Arrays: Represents lists of elements.
   - Functions: Represents blocks of reusable code.

3. **Operators:**
   JavaScript supports various operators for arithmetic, comparison, logical operations, etc. For example:
   - Arithmetic Operators: `+`, `-`, `*`, `/`, `%`.
   - Comparison Operators: `===`, `!==`, `<`, `>`, `<=`, `>=`.
   - Logical Operators: `&&` (AND), `||` (OR), `!` (NOT).

4. **Conditional Statements:**
   JavaScript allows you to make decisions using `if`, `else if`, and `else` statements.
   ```javascript
   if (condition) {
     // code to execute if the condition is true
   } else if (anotherCondition) {
     // code to execute if the 'else if' condition is true
   } else {
     // code to execute if all conditions are false
   }
   ```

5. **Loops:**
   JavaScript provides different types of loops, such as `for`, `while`, and `do-while`, to execute code repeatedly.
   ```javascript
   for (let i = 0; i < 5; i++) {
     // code to execute inside the loop
   }

   while (condition) {
     // code to execute inside the loop
   }

   do {
     // code to execute inside the loop
   } while (condition);
   ```

6. **Functions:**
   Functions are blocks of reusable code that perform a specific task. They can take parameters and return values.
   ```javascript
   function greet(name) {
     return "Hello, " + name + "!";
   }

   const result = greet("John");
   console.log(result); // Output: "Hello, John!"
   ```

7. **Arrays:**
   Arrays are collections of elements, and each element can be accessed by its index.
   ```javascript
   const fruits = ["apple", "banana", "orange"];
   console.log(fruits[0]); // Output: "apple"
   ```

8. **Objects:**
   Objects are collections of key-value pairs and are used to represent complex data structures.
   ```javascript
   const person = {
     name: "John",
     age: 30,
     city: "New York",
   };
   console.log(person.name); // Output: "John"
   ```

9. **DOM Manipulation:**
   JavaScript allows you to interact with the Document Object Model (DOM) to manipulate web page elements dynamically.
   ```javascript
   const element = document.getElementById("myElement");
   element.textContent = "Hello, World!";
   ```

10. **Event Handling:**
    You can add event listeners to respond to user interactions, such as clicks and keypresses.
    ```javascript
    const button = document.getElementById("myButton");
    button.addEventListener("click", function () {
      console.log("Button clicked!");
    });
    ```

These are just the basics of JavaScript. As you delve deeper into JavaScript, you'll discover more advanced concepts like closures, asynchronous programming, promises, and modern ES6 features, which can significantly enhance your development skills. JavaScript is a powerful language with a vast ecosystem of libraries and frameworks, making it a versatile tool for various types of web development projects.

## Parameters vs arguments
In the context of programming and functions, "parameters" and "arguments" refer to different concepts, but they are often used interchangeably. Let's clarify the difference between them:

1. **Parameters:**
   Parameters are variables listed in the function's declaration and serve as placeholders for the values that the function will receive when it is called. They act as inputs to the function and define the expected data types and order of the values that the function requires to perform its task.

   In function syntax, parameters are defined within parentheses following the function name:

   ```javascript
   function add(a, b) {
     return a + b;
   }
   ```

   In this example, `a` and `b` are the parameters of the `add` function.

2. **Arguments:**
   Arguments, on the other hand, are the actual values or expressions passed to a function when it is invoked. They are the concrete values that are substituted for the parameters of the function during the function call.

   When calling a function, the arguments are specified within the parentheses:

   ```javascript
   const result = add(3, 5);
   ```

   In this case, `3` and `5` are the arguments passed to the `add` function. During the function call, the parameter `a` will take the value `3`, and the parameter `b` will take the value `5`. The function will then return the sum of the arguments, which is `8`.

In summary, parameters are defined in the function declaration and represent the expected inputs, while arguments are the actual values passed to the function when it is called. When you call a function, you provide arguments that correspond to the function's parameters, and the function uses those arguments to perform its operation and return a result.


## Javascript Functions

Sure! Let's explain closure, currying, compose, and functional purity with sample code for each concept:

1. **Closure:**
   A closure is a function that remembers the variables in its lexical scope, even if the function is executed outside that scope.

   ```javascript
   function outerFunction() {
     const outerVariable = 10;

     function innerFunction() {
       console.log(outerVariable); // Accessing outerVariable through closure
     }

     return innerFunction;
   }

   const closureFunction = outerFunction();
   closureFunction(); // Output: 10
   ```

   In this example, the `innerFunction` forms a closure and remembers the `outerVariable` from its lexical scope (the `outerFunction`).

2. **Currying:**
   Currying is a technique of converting a function that takes multiple arguments into a sequence of functions that take a single argument.

   ```javascript
   function add(x) {
     return function (y) {
       return x + y;
     };
   }

   const addFive = add(5);
   console.log(addFive(3)); // Output: 8
   ```

   The `add` function is curried, allowing us to create new functions with specific arguments like `addFive` that adds 5 to any given number.

3. **Compose:**
   Compose is a functional programming concept where functions are combined to form a new function by applying the output of one function as the input of another.

   ```javascript
   function addTwo(x) {
     return x + 2;
   }

   function multiplyByThree(x) {
     return x * 3;
   }

   const composedFunction = (x) => multiplyByThree(addTwo(x));
   console.log(composedFunction(4)); // Output: 18
   ```

   In this example, `composedFunction` is created by composing the `addTwo` and `multiplyByThree` functions.

4. **Functional Purity:**
   Functional purity is a concept where a function's output solely depends on its input and does not have any side effects on the external state.

   ```javascript
   const pureFunction = (x, y) => x + y;
   console.log(pureFunction(3, 5)); // Output: 8

   let externalState = 10;
   const impureFunction = (x) => {
     externalState += x;
     return externalState;
   };
   console.log(impureFunction(5)); // Output: 15
   console.log(impureFunction(3)); // Output: 18
   ```

   In the `pureFunction`, the output depends solely on its input, while `impureFunction` has side effects by modifying the external `externalState`.

These advanced concepts in functional programming can help write cleaner, more maintainable, and predictable code by emphasizing the use of pure functions and functional composition.