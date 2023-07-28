## SECTION 1
###  1. **What is a JavaScript engine?**
 A JavaScript engine is a program or interpreter that executes JavaScript code. It takes in JavaScript source code and translates it into machine code or bytecode, which the computer's processor can understand and execute.

### 2. **Name some popular JavaScript engines.**
 V8 (used in Chrome and Node.js), SpiderMonkey (used in Firefox), JavaScriptCore (used in Safari), Chakra (used in older versions of Microsoft Edge), and others.

### 3. **What is the role of a compiler in JavaScript?**
 A compiler translates the entire source code of a program into machine code or bytecode before execution. It optimizes the code for performance since it knows the entire code upfront.

### 4. **What is the role of an interpreter in JavaScript?**
 An interpreter executes the JavaScript code line by line without the need for prior translation into machine code. It directly interprets and executes the code.

### 5. **Explain Just-In-Time (JIT) compilation in JavaScript engines.**
 JIT compilation is a hybrid approach where the JavaScript engine combines both interpreter and compiler techniques. It initially uses an interpreter for faster startup and then, based on profiling data, selectively compiles frequently executed code segments into optimized machine code to improve performance.

### 6. **What is the Call Stack in JavaScript?**
 The Call Stack is a data structure used by JavaScript engines to manage function calls. It keeps track of the currently executing function and its execution context. When a function is called, a new frame is added to the stack, and when a function returns, its frame is removed from the stack.

### 7. **Explain the concept of Execution Context in JavaScript.**
 Execution Context is an abstract concept used to manage the execution of code. It contains information about the environment in which the code is executing, such as variable scope, function references, and the value of the "this" keyword. Every time a function is called, a new execution context is created and added to the call stack.

### 8. **What are the two phases of Execution Context creation?**
 The two phases are:
   - **Creation Phase:** In this phase, the scope chain, variable environment, and the value of "this" are set up, and function declarations are hoisted.
   - **Execution Phase:** In this phase, the code is executed line by line, and variables are assigned their values.

### 9. **What is the difference between the Call Stack and the Task Queue (Event Queue)?**
 The Call Stack is responsible for managing function calls and their respective execution contexts, while the Task Queue holds tasks (such as events and callbacks) that are waiting to be executed after the current execution stack is empty.

### 10. **What is the event loop in JavaScript, and how does it work?**
 The event loop is a crucial mechanism in JavaScript that allows handling asynchronous operations. It continuously checks the Call Stack and the Task Queue. When the Call Stack is empty, it takes the first task from the Task Queue and pushes it onto the Call Stack for execution.

## SECTION 2

### 1. **What is Babel, and why is it used in modern web development?**
   Babel is a JavaScript compiler that allows developers to write modern JavaScript code (using the latest ECMAScript features) and convert it into backward-compatible versions to ensure compatibility with older browsers.

### 2. **What are the benefits of using TypeScript over plain JavaScript?**
 TypeScript is a superset of JavaScript that adds static typing, interfaces, and other features, providing better tooling, improved code quality, and enhanced maintainability.

### 3. **Explain WebAssembly and its role in web development.**
WebAssembly is a binary instruction format that allows running code written in languages other than JavaScript, such as C, C++, and Rust, in web browsers. It significantly improves performance, making complex tasks possible on the web.

### 4. **What is the Call Stack, and how does it work in JavaScript?**
The Call Stack is a data structure that keeps track of function calls during program execution. It operates on a last-in, first-out (LIFO) basis, adding function calls to the stack when invoked and removing them when the functions complete their execution.

### 5. **Explain the Memory Heap in JavaScript.**
The Memory Heap is the region in memory where objects and variables are allocated during the runtime of a JavaScript program. It is managed by the JavaScript engine.

### 6. **What are Web APIs in JavaScript? Give some examples.**
Web APIs are browser-provided interfaces that allow JavaScript to interact with the web environment. Examples include DOM (Document Object Model) API, Fetch API for making network requests, and Web Storage API for client-side storage.

### 7. **How is JavaScript converted into machine code in modern browsers?**
Modern JavaScript engines use a combination of Just-In-Time (JIT) compilation and interpretation. The engine first parses the JavaScript code, converts it into an intermediate representation, and then compiles parts of the code into optimized machine code, which is executed directly by the CPU.

### 8. **What are memory leaks in JavaScript, and how can they be avoided?**
Memory leaks occur when a program unintentionally retains references to objects that are no longer needed, preventing their garbage collection. They can be avoided by cleaning up event listeners, timers, and circular references when they are no longer required.

### 9. **Explain garbage collection in JavaScript.**
 Garbage collection is the process of automatically reclaiming memory occupied by objects that are no longer reachable in the program. JavaScript engines handle this process by periodically identifying and freeing up memory occupied by unused objects.

### 10. **Why is JavaScript considered a single-threaded programming language?**
JavaScript is single-threaded because it operates on a single main thread in the browser. This means it can only perform one task at a time, and concurrent tasks must be managed using techniques like asynchronous programming.

### 11. **What is a JavaScript runtime environment?**
 A JavaScript runtime environment provides the necessary tools and resources for executing JavaScript code. Browsers provide a runtime environment for JavaScript on the client-side, while Node.js provides a runtime environment for JavaScript on the server-side.

### 12. **Explain Node.js and its main features.**
Node.js is an open-source, server-side JavaScript runtime environment that allows running JavaScript code outside the browser. It has a non-blocking I/O model, which makes it efficient for handling concurrent operations, making it suitable for building scalable applications.

## SECTION 3

### 1. **What is an Execution Context in JavaScript?**
 An execution context is a container that holds information about the execution of a function, including variable scope, function arguments, `this` value, and the reference to the outer environment (lexical environment) of the function.

### 2. **Explain the concept of Lexical Environment in JavaScript.**
The lexical environment is a part of the execution context that holds identifiers (variable and function names) and their corresponding values. It forms a hierarchical structure and helps in determining the scope of identifiers during variable lookups.

### 3. **What is Hoisting in JavaScript?**
Hoisting is a behavior in JavaScript where variable and function declarations are moved to the top of their respective scope during the creation phase of the execution context. However, only declarations are hoisted, not the assignments.

### 4. **Describe Function Invocation in JavaScript.**
Function invocation refers to calling a function in JavaScript. It can be done using various methods, such as function call `()`, function apply `apply()`, and function bind `bind()`.

### 5. **What is the purpose of the `arguments` keyword in JavaScript functions?**
The `arguments` keyword represents an array-like object containing all the arguments passed to a function, regardless of the number of parameters declared in the function's signature.

### 6. **Explain the concept of Variable Environment in JavaScript.**
The variable environment is a part of the lexical environment that specifically deals with variables. It stores declared variables and functions in memory during the creation phase.

### 7. **What is the Scope Chain in JavaScript?**
The scope chain is a linked list of lexical environments. It helps in finding variables during variable lookup by traversing up the chain until the variable is found or until the global environment is reached.

### 8. **What is the difference between Function Scope and Block Scope?**
Function scope means variables declared within a function are accessible only within that function, while block scope means variables declared with `let` and `const` are limited to the block in which they are defined.

### 9. **What are Global Variables in JavaScript, and how are they accessed?**
Global variables are variables declared outside any function or block, making them accessible throughout the entire program. They can be accessed directly within any scope.

### 10. **Explain what IIFE (Immediately Invoked Function Expression) is and why it's used.**
 An IIFE is a JavaScript function that is executed immediately after it is defined. It is often used to create a new scope and avoid polluting the global scope, making it useful for encapsulation and avoiding naming conflicts.

```javascript
(function () {
  const name = "John";
  console.log(`Hello, ${name}! This is an IIFE.`);
})();

```

### 11. **What is the significance of the `this` keyword in JavaScript?**

`this` is the object that the function is a property of 

The `this` keyword refers to the context in which a function is called. Its value is determined by the way a function is invoked, and it can change dynamically depending on the calling context.

### 12. **Differentiate between Dynamic Scope and Lexical Scope.**
Lexical scope is determined by the location of a function's definition, while dynamic scope is determined by the location of a function's call. JavaScript uses lexical scope, which means it looks up variables based on the nesting of functions in the source code.

### 13. **Explain the concepts of `call`, `apply`, and `bind` in JavaScript.**
`call`, `apply`, and `bind` are methods used to set the `this` value explicitly when invoking a function. `call` and `apply` allow immediate function invocation, whereas `bind` creates a new function with the specified `this` value, which can be invoked later.

```javascript
function greet(name) {
  console.log(`Hello, ${name}!`);
}

greet("Alice"); // Hello, Alice!
greet.call(null, "Bob"); // Hello, Bob!
greet.apply(null, ["Carol"]); // Hello, Carol!
const greetAlice = greet.bind(null, "Alice");
greetAlice(); // Hello, Alice!

```

### 14. **What is Currying in JavaScript?**
Currying is a technique in functional programming where a function that takes multiple arguments is transformed into a series of functions, each taking a single argument. It allows partial function application and function composition.

```javascript

// Curried function
const add = (a) => (b) => (c) => a + b + c;

// Partial application of arguments
const add5 = add(5);
const add5And6 = add5(6);

// Final result
console.log(add5And6(7)); // Output: 18 (5 + 6 + 7)

```

### 15. **Explain the difference between Context and Scope in JavaScript.**
Scope refers to the visibility and accessibility of variables in a particular part of the code, while context refers to the object to which the `this` keyword refers within a function.

## SECTION 4

### 1.Primitive vs non-primitive types
In JavaScript, there are two main categories of data types: primitive types and non-primitive types (also known as reference types). Understanding the difference between these types is crucial for working effectively with JavaScript.

**Primitive Types:**
1. **Number:** Represents both integer and floating-point numbers. Examples: `5`, `3.14`, `NaN` (Not a Number).
2. **String:** Represents a sequence of characters enclosed in single ('') or double ("") quotes. Examples: `'Hello'`, `"JavaScript"`.
3. **Boolean:** Represents a logical value: `true` or `false`.
4. **Undefined:** Represents a variable that has been declared but not assigned a value. Variables are automatically initialized with `undefined`.
5. **Null:** Represents the intentional absence of any object value. It is often used to signify that a variable does not point to any object.
6. **Symbol (ES6):** Represents a unique and immutable value that can be used as an identifier for object properties.

Primitive types are immutable, meaning their values cannot be changed once they are assigned. For example:

```javascript
let x = 5;
let y = x; // y is assigned the value of x (5)
x = 10;    // Changing the value of x (y remains 5)

console.log(x); // Output: 10
console.log(y); // Output: 5
```

**Non-Primitive Types (Reference Types):**
1. **Object:** Represents a collection of key-value pairs. Objects are mutable and can contain properties and methods.
2. **Array:** A special type of object used to store multiple values in a single variable. It is an ordered list of elements.
3. **Function:** A subtype of object used to define reusable blocks of code.
4. **Date:** Represents a specific point in time and date.
5. **RegExp:** Represents a regular expression, used for pattern matching within strings.

Non-primitive types are mutable, meaning their values can be changed after they are created. When you assign a non-primitive value to a variable or pass it as an argument to a function, you are actually assigning/passing a reference to the memory location where the actual value is stored. For example:

```javascript
let arr1 = [1, 2, 3];
let arr2 = arr1; // arr2 points to the same memory location as arr1

arr1.push(4);    // This modifies the array at the memory location
console.log(arr1); // Output: [1, 2, 3, 4]
console.log(arr2); // Output: [1, 2, 3, 4] (arr2 reflects the change made to arr1)
```

In this example, both `arr1` and `arr2` refer to the same memory location, so changes made to `arr1` are also reflected in `arr2`.

It's important to be aware of these differences when working with data in JavaScript, as they can lead to unexpected behavior if not properly understood.

## 2. Shallow Clone vs deep clone

Sure! Shallow cloning creates a new object with the same top-level properties as the original object, but it shares references to nested objects or arrays. There are several ways to perform shallow cloning in JavaScript. Let's explore them and then compare shallow cloning with deep cloning:

**Ways to perform Shallow Cloning:**

1. **Spread Operator:**
   ```javascript
   const originalObject = { name: "John", age: 30 };
   const shallowClone = { ...originalObject };
   ```

2. **Object.assign():**
   ```javascript
   const originalObject = { name: "John", age: 30 };
   const shallowClone = Object.assign({}, originalObject);
   ```

3. **Array.slice():**
   For shallow cloning arrays:
   ```javascript
   const originalArray = [1, 2, 3];
   const shallowClone = originalArray.slice();
   ```

Shallow cloning and deep cloning are two different approaches to create copies of objects or arrays in JavaScript. The main difference between them lies in how they handle nested objects or arrays within the original object. Let's explore each concept in detail:

**Shallow Cloning:**
Shallow cloning creates a new object (or array) with the same top-level properties as the original object. However, if the original object contains nested objects or arrays, the new object will have references to those nested objects or arrays, not new copies. In other words, the nested objects are still shared between the original and cloned objects.

**Deep Cloning:**
Deep cloning creates a completely independent copy of the original object, including all nested objects and arrays. The new copy is not linked in any way to the original object, so modifications to one will not affect the other.

Here's an example of deep cloning using a common approach in JavaScript:

```javascript
const originalObject = {
  name: "John",
  age: 30,
  address: {
    city: "New York",
    country: "USA",
  },
};

// Deep clone using JSON.parse and JSON.stringify
const deepClone = JSON.parse(JSON.stringify(originalObject));

console.log(originalObject.address.city); // Output: "New York"
console.log(deepClone.address.city);      // Output: "New York"

// Modifying a nested property in the clone won't affect the original
deepClone.address.city = "Los Angeles";
console.log(originalObject.address.city); // Output: "New York"
console.log(deepClone.address.city);      // Output: "Los Angeles"
```

In this example, the `deepClone` is created using `JSON.parse(JSON.stringify(originalObject))`. It creates an independent copy of the `originalObject`, including the nested objects.

Keep in mind that deep cloning using `JSON.parse(JSON.stringify())` has limitations. It won't work with objects that have circular references or non-serializable properties like functions or `undefined`.

Depending on your specific use case, you may choose either shallow cloning or deep cloning to create copies of objects or arrays in JavaScript.

### 3. Deep Clone new way

### structuredClone()

For the longest time, you had to resort to workarounds and libraries to create a deep copy of a JavaScript object. However, most browsers have a new structuredClone(), a built-in function for deep-copying!

```javascript
const myDeepCopy = structuredClone(myOriginal);
```

### 4. Type Coercion

**Type Coercion in JavaScript:**

Type coercion is the process of automatically converting one data type to another during operations or comparisons in JavaScript.

**Implicit Type Coercion:**
- Occurs automatically during operations or comparisons between values of different types.
- Can lead to unexpected results if not understood properly.
- Example:
  ```javascript
  let num = 5;
  let str = "10";

  let result = num + str; // Result will be a string: "510"
  ```

**Explicit Type Coercion:**
- Requires manual conversion of one data type to another using functions or methods provided by JavaScript.
- Provides more control and clarity in code.
- Example:
  ```javascript
  let numStr = "15";
  let num = Number(numStr); // Explicitly converting 'numStr' to a number

  console.log(typeof num); // Output: "number"
  ```

**Comparison of Implicit and Explicit Type Coercion:**
- Implicit type coercion happens automatically without developer intervention, while explicit type coercion requires manual conversion.
- Implicit type coercion can lead to unexpected behavior and should be used with caution, whereas explicit type coercion provides more predictability in code.
- Developers should be aware of both types of coercion to write reliable and bug-free code.

### 3. Strong type / weak type / static type / dynamic type

**Weak Typing vs. Strong Typing:**
1. **Weak Typing:** In weakly typed languages, data types are loosely enforced, and implicit type coercion is common. Operations between different data types are allowed, and the language will automatically perform type conversions when necessary. This can lead to unexpected results and errors if not carefully managed.

   Example (JavaScript - Weak Typing):
   ```javascript
   let num = 5;
   let str = "10";

   let result = num + str; // Implicit type coercion: result will be "510"
   ```

2. **Strong Typing:** In strongly typed languages, data types are strictly enforced, and explicit type conversions are required. Operations between different data types are not allowed unless explicitly converted. This makes the code more predictable and helps catch type-related errors during development.

   Example (C# - Strong Typing):
   ```csharp
   int num = 5;
   string str = "10";

   // This would result in a compilation error, as C# enforces strong typing:
   // string result = num + str;
   ```

**Static Typing vs. Dynamic Typing:**
1. **Static Typing:** In statically typed languages, variable types are defined and checked at compile-time. Once a variable is declared with a specific type, its type cannot be changed. Type errors are caught during compilation, making it easier to detect and fix bugs early in the development process.

   Example (Java - Static Typing):
   ```java
   int num = 5;
   // Compilation error: Incompatible types
   // num = "10";
   ```

2. **Dynamic Typing:** In dynamically typed languages, variable types are determined at runtime. A variable can hold values of any type, and its type can change during execution. Type errors are detected only during runtime, which may lead to less predictability and more challenging debugging.

   Example (Python - Dynamic Typing):
   ```python
   num = 5
   print(num)  # Output: 5

   num = "10"
   print(num)  # Output: "10"
   ```

**Summary:**
- **Weak Typing** allows implicit type coercion and loose enforcement of data types, while **Strong Typing** enforces strict data type rules and requires explicit type conversions.
- **Static Typing** checks and defines variable types at compile-time, ensuring type safety before execution, while **Dynamic Typing** determines variable types at runtime, providing more flexibility but with potentially less predictability.
- The choice between these paradigms depends on the development requirements, team preferences, and the desired level of code safety and predictability. Each approach has its advantages and trade-offs.

###  4. Introduce static type in javascript 

In JavaScript, the language is generally considered to be dynamically typed, meaning the data types of variables are determined at runtime. This is because JavaScript is designed to be flexible, allowing variables to hold values of any data type, and the type of a variable can change during the execution of a program.

Static type checkers or type annotations help catch type-related errors during development before the code is executed. It allows developers to define and enforce data types for variables, function parameters, and return values.

Popular static type checkers for JavaScript include:

1. **TypeScript:** TypeScript is a superset of JavaScript that adds static typing to the language. It allows developers to define types for variables, functions, classes, and interfaces. TypeScript code is compiled to JavaScript, and the type checker helps catch errors during the compilation process.

2. **Flow:** Flow is a static type checker developed by Facebook for JavaScript. It allows developers to add type annotations to their JavaScript code and checks for type errors during development.

By using static type checkers like TypeScript or Flow, developers can benefit from enhanced code readability, early detection of type-related errors, improved collaboration in teams, and better code documentation.

Here's a simple example of static typing with TypeScript:

```typescript
// TypeScript code with static typing
function addNumbers(a: number, b: number): number {
  return a + b;
}

const result: number = addNumbers(5, 10); // No type error
const invalidResult: number = addNumbers(5, "10"); // Type error: Argument of type 'string' is not assignable to parameter of type 'number'
```

To introduce static typing in JavaScript, you can use TypeScript, which is a superset of JavaScript that adds static typing to the language. TypeScript allows you to define and enforce data types for variables, function parameters, and return values, providing enhanced code readability, early detection of type-related errors, improved code documentation, and better collaboration within teams.

Here's a step-by-step guide on how to introduce static typing in JavaScript using TypeScript:

1. **Install TypeScript:**
   Start by installing TypeScript globally on your system using npm (Node.js Package Manager) if you haven't already:
   ```
   npm install -g typescript
   ```

2. **Create a TypeScript File:**
   Save your JavaScript code in a `.ts` file. For example, you can create a file named `example.ts`.

3. **Add Type Annotations:**
   In TypeScript, you add type annotations using `:` followed by the data type after the variable name, function parameters, or function return type.

   Example:
   ```typescript
   // example.ts
   function addNumbers(a: number, b: number): number {
     return a + b;
   }

   const num1: number = 5;
   const num2: number = 10;
   const result: number = addNumbers(num1, num2);
   ```

4. **Compile TypeScript to JavaScript:**
   TypeScript code needs to be compiled into regular JavaScript before it can be executed. Use the TypeScript compiler (`tsc`) to transpile your TypeScript code to JavaScript.

   ```
   tsc example.ts
   ```

   This will generate a new file named `example.js` with the compiled JavaScript code.

5. **Run the JavaScript Code:**
   Once you have the compiled JavaScript file, you can run it using Node.js or any JavaScript environment as you would with regular JavaScript files.

   ```
   node example.js
   ```

6. **Fix Type Errors:**
   During the compilation process, TypeScript will report any type errors it finds in your code. Review the error messages, fix the type-related issues, and recompile your code until there are no more errors.

   Example of a type error in TypeScript:
   ```
   example.ts:8:24 - error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
   ```

By following these steps, you can introduce static typing to your JavaScript codebase using TypeScript. TypeScript allows you to benefit from static type checking and other advanced features while still enjoying the familiarity of JavaScript. As your codebase grows, static typing can help catch errors early, improve code quality, and make your codebase more maintainable and scalable.
