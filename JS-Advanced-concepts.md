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
