
1. **What is a JavaScript engine?**
   Answer: A JavaScript engine is a program or interpreter that executes JavaScript code. It takes in JavaScript source code and translates it into machine code or bytecode, which the computer's processor can understand and execute.

2. **Name some popular JavaScript engines.**
   Answer: V8 (used in Chrome and Node.js), SpiderMonkey (used in Firefox), JavaScriptCore (used in Safari), Chakra (used in older versions of Microsoft Edge), and others.

3. **What is the role of a compiler in JavaScript?**
   Answer: A compiler translates the entire source code of a program into machine code or bytecode before execution. It optimizes the code for performance since it knows the entire code upfront.

4. **What is the role of an interpreter in JavaScript?**
   Answer: An interpreter executes the JavaScript code line by line without the need for prior translation into machine code. It directly interprets and executes the code.

5. **Explain Just-In-Time (JIT) compilation in JavaScript engines.**
   Answer: JIT compilation is a hybrid approach where the JavaScript engine combines both interpreter and compiler techniques. It initially uses an interpreter for faster startup and then, based on profiling data, selectively compiles frequently executed code segments into optimized machine code to improve performance.

6. **What is the Call Stack in JavaScript?**
   Answer: The Call Stack is a data structure used by JavaScript engines to manage function calls. It keeps track of the currently executing function and its execution context. When a function is called, a new frame is added to the stack, and when a function returns, its frame is removed from the stack.

7. **Explain the concept of Execution Context in JavaScript.**
   Answer: Execution Context is an abstract concept used to manage the execution of code. It contains information about the environment in which the code is executing, such as variable scope, function references, and the value of the "this" keyword. Every time a function is called, a new execution context is created and added to the call stack.

8. **What are the two phases of Execution Context creation?**
   Answer: The two phases are:
   - **Creation Phase:** In this phase, the scope chain, variable environment, and the value of "this" are set up, and function declarations are hoisted.
   - **Execution Phase:** In this phase, the code is executed line by line, and variables are assigned their values.

9. **What is the difference between the Call Stack and the Task Queue (Event Queue)?**
   Answer: The Call Stack is responsible for managing function calls and their respective execution contexts, while the Task Queue holds tasks (such as events and callbacks) that are waiting to be executed after the current execution stack is empty.

10. **What is the event loop in JavaScript, and how does it work?**
    Answer: The event loop is a crucial mechanism in JavaScript that allows handling asynchronous operations. It continuously checks the Call Stack and the Task Queue. When the Call Stack is empty, it takes the first task from the Task Queue and pushes it onto the Call Stack for execution.

