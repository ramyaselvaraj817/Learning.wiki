

1. **Question: What are the primitive data types in JavaScript?**

> The primitive data types in JavaScript are `Number`, `String`, `Boolean`, `Undefined`, `Null`, and `Symbol`.

2. **Question: What is the difference between `let`, `const`, and `var` for declaring variables?**
  
> `let` and `const` were introduced in ES6, while `var` has been used in previous versions of JavaScript. The main differences are:
>    - Variables declared with `let` and `const` have block scope, whereas variables declared with `var` have function scope.
>    - `const` is used for variables whose values should not change, while `let` allows reassigning values.

3. **Question: What is the difference between `==` and `===` in JavaScript?**
   
> `==` is the equality operator, which performs type coercion before comparison, while `===` is the strict equality operator, which checks both value and type without coercion.

4. **Question: Explain hoisting in JavaScript.**
   
>  Hoisting is a behavior in JavaScript where variable and function declarations are moved to the top of their respective scopes during the compilation phase. However, only declarations are hoisted, not the assignments.

5. **Question: How can you handle asynchronous operations in JavaScript?**

> Asynchronous operations in JavaScript can be handled using callbacks, Promises, or async/await. Promises and async/await provide more readable and structured code for handling asynchronous tasks.

6. **Question: What is the `this` keyword in JavaScript?**
  >  In JavaScript, `this` refers to the object that is currently executing the function. The value of `this` depends on how the function is called.

7. **Question: What are closures in JavaScript?**
> Closures are functions that have access to variables from their containing (enclosing) functions, even after the outer function has finished executing. They allow preserving the state of variables across multiple function calls.

8. **Question: How do you create an object in JavaScript?**
 >  Objects in JavaScript can be created using object literals `{}`, the `new` keyword with a constructor function, or by using ES6 class syntax.

9. **Question: How do you iterate over an array in JavaScript?**
   >  You can iterate over an array in JavaScript using traditional `for` loops, `forEach` method, `for...of` loop, or array methods like `map`, `filter`, etc.

10. **Question: What is the purpose of the `use strict` directive in JavaScript?**
>    The `'use strict'` directive enables strict mode in JavaScript, which enforces stricter parsing and error handling, helps avoid common pitfalls, and improves code quality.

11. **Question: What is a self-invoking function?**
> A self-invoking function, also known as an Immediately Invoked Function Expression (IIFE), is a function that is executed immediately after it is defined. It is wrapped in parentheses followed by another pair of parentheses to invoke it.

>    Example:
>    ```javascript
>    (function () {
>      console.log('I am a self-invoking function.');
>    })();
   ```

12. **Question: How do you clone an object in JavaScript?**
>   Cloning an object in JavaScript can be tricky due to the reference behavior. One way to shallow clone an object is using the spread operator (`...`).

>    Example:
>    ```javascript
>    const originalObj = { name: 'John', age: 30 };
>    const clonedObj = { ...originalObj };
>    ```

5. **Question: What is event bubbling and event capturing in JavaScript?**
>   Event bubbling and event capturing are two phases of the event propagation process. When an event is triggered on a DOM element, it can propagate up the DOM tree (bubbling) or down the DOM tree (capturing). Bubbling is the default behavior.

6. **Question: What is a Promise in JavaScript?**
>  A Promise is an object representing the eventual completion (or failure) of an asynchronous operation and its resulting value. Promises help in handling asynchronous code more elegantly and provide a better approach for error handling.

7. **Question: Explain the concept of prototypal inheritance in JavaScript.**
>  In JavaScript, every object has a prototype from which it inherits properties and methods. When accessing a property or method on an object, JavaScript looks up the prototype chain until it finds the property or reaches the top-level `Object.prototype`. This is known as prototypal inheritance.

8. **Question: What is the difference between `null` and `undefined` in JavaScript?**
>   `null` represents an intentional absence of value, whereas `undefined` represents the absence of a value that has not been initialized. `null` is a value that can be assigned to a variable, while `undefined` is the default value for uninitialized variables.

9. **Question: How can you handle errors in asynchronous code with `async/await`?**
>   In `async/await` functions, you can use a `try...catch` block to handle errors. Any errors that occur within the `try` block can be caught and handled in the `catch` block.

>    Example:
>    ```javascript
>    async function fetchData() {
>      try {
>        const response = await fetch('https://api.example.com/data');
>        const data = await response.json();
>        console.log(data);
>      } catch (error) {
>        console.error('Error fetching data:', error);
>      }
>    }
>    ```

10. **Question: What is the `bind()` method in JavaScript?**
>     The `bind()` method is used to create a new function with the same function body as the original function but with a fixed value for the `this` keyword. It allows you to set the context in which a function is invoked.

>    Example:
>    ```javascript
>    const obj = {
>      name: 'John',
>      greet() {
>        console.log('Hello, ' + this.name);
>      },
>    };

>    const boundFunction = obj.greet.bind(obj);
>    boundFunction(); // Output: "Hello, John"
   ```


