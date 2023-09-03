## Introduction
As a programming language, JavaScript is widely used in web development for creating interactive and dynamic user interfaces. It was created by Brendan Eich in 1995 under the name Mocha, which was later changed to LiveScript, and finally to JavaScript.

The ECMAScript standard is developed and maintained by Ecma International, a Swiss-based standards organization, and it is officially designated as ECMA-262. This standard serves as the foundation of JavaScript, and its versions directly influence the development and evolution of the language. In this article, we'll provide an overview of the ECMAScript evolution, offering insights into some of the key updates in each version.

ECMASCRIPT DEFINITION

ECMAScript is a standard for scripting languages, including JavaScript, JScript, and ActionScript. It is also best known as a JavaScript standard 
ECMAScript provides the rules, details, and guidelines that a scripting language must observe to be considered ECMAScript compliant.

## Features introduced

1. ECMAScript 6 (ES6) - Released in 2015:

   - Arrow Functions
   - Classes
   - Template Literals
   - Destructuring Assignment
   - Default Parameters
   - Rest and Spread Operators
   - Let and Const
   - Modules (import/export)
   - Promises
   - Symbol
   - Iterators and Generators
   - Maps and Sets
   - And more...

2. ECMAScript 7 (ES7) - Released in 2016:

   - Array.prototype.includes()
   - Exponentiation Operator (\*\*)
   - Async Functions (with `await` in regular functions)
   - And more...

3. ECMAScript 8 (ES8) - Released in 2017:

   - String Padding (String.prototype.padStart() and String.prototype.padEnd())
   - Object.values() and Object.entries()
   - Object.getOwnPropertyDescriptors()
   - Async Functions with `await` in Object Properties
   - Trailing Commas in Function Parameters Lists and Calls (e.g., function(param1, param2,))
   - And more...

4. ECMAScript 9 (ES9) - Released in 2018:

   - Asynchronous Iteration (for-await-of)
   - Rest/Spread Properties for Objects
   - Promise.prototype.finally()
   - RegExp Improvements (Named Capture Groups, DotAll Flag)
   - Optional Catch Binding
   - Updated Function.prototype.toString()
   - Shared Memory and Atomics (Atomics.wake() and Atomics.wait())
   - And more...

5. ECMAScript 10 (ES10) - Released in 2019:

   - Array.prototype.flat() and Array.prototype.flatMap()
   - String.prototype.trimStart() and String.prototype.trimEnd()
   - Optional Catch Binding (_)
   - Object.fromEntries()
   - Symbol.prototype.description
   - BigInt Data Type
   - globalThis Object
   - And more...

6. ECMAScript 11 (ES11) - Released in 2020:

   - String.prototype.matchAll()
   - Dynamic Import (import())
   - Promise.allSettled()
   - Optional Chaining (?.) and Nullish Coalescing (??)
   - And more...

7. ECMAScript 12 (ES12) - Released in 2021:

   - String.prototype.replaceAll()
   - Numeric Separators
   - Promise.any()
   - Logical Assignment Operators (||=, &&=, ??=)
   - String.prototype.trimStart() and String.prototype.trimEnd() (Standardized)
   - AggregateError
   - WeakRef and FinalizationRegistry
   - And more...

8. ECMAScript 13 (ES13) - 2022

   * Class Field Declarations
   * Private Methods and Fields
   * Await Operator at the Top Level
   * Static Class Fields and Static Private Methods
   * Class static Block
   * Exist Checks for Private Fields
   * at() Method for Indexing
   * RegExp Match Indices
   * Object.hasOwn() Method
   * Error Cause
   * Array Find from Last

## ECMAScript 6 (2015)
ES6 (ECMAScript 2015) introduced many new features that enhanced the capabilities of JavaScript. Here is a list of some of the prominent features along with code examples for each:

1. **let and const Declarations:**
   ES6 introduced block-scoped variables using `let` and constants using `const`.

   ```javascript
   // let example
   let count = 0;
   if (true) {
     let count = 10; // Different variable, scoped within the if block
     console.log(count); // Output: 10
   }
   console.log(count); // Output: 0

   // const example
   const PI = 3.14;
   // PI = 3.14159; // Error: Cannot reassign a constant variable
   ```

2. **Arrow Functions:**
   Arrow functions offer a concise syntax and automatically bind the value of `this`.

   ```javascript
   // Regular function
   function add(a, b) {
     return a + b;
   }

   // Arrow function
   const add = (a, b) => a + b;
   ```

3. **Template Literals:**
   Template literals allow multiline strings and string interpolation using backticks.

   ```javascript
   const name = "John";
   const age = 30;
   console.log(`My name is ${name} and I am ${age} years old.`);
   ```

4. **Enhanced Object Literals:**
   ES6 introduced a shorthand syntax for defining object properties and methods.

   ```javascript
   const name = "John";
   const age = 30;

   // Old syntax
   const person = {
     name: name,
     age: age,
     sayHello: function() {
       console.log(`Hello, my name is ${this.name} and I am ${this.age} years old.`);
     }
   };

   // ES6 syntax
   const person = {
     name,
     age,
     sayHello() {
       console.log(`Hello, my name is ${this.name} and I am ${this.age} years old.`);
     }
   };
   ```

5. **Destructuring Assignment:**
   Destructuring allows extracting values from arrays or objects into individual variables.

   ```javascript
   const numbers = [1, 2, 3];

   // Old syntax
   const firstNumber = numbers[0];
   const secondNumber = numbers[1];

   // ES6 syntax
   const [firstNumber, secondNumber] = numbers;
   ```

6. **Spread Operator:**
   The spread operator allows expanding elements from arrays and objects.

   ```javascript
   const arr1 = [1, 2, 3];
   const arr2 = [4, 5, 6];

   // Concatenate arrays using spread operator
   const combinedArray = [...arr1, ...arr2];

   const person = { name: "John", age: 30 };
   const updatedPerson = { ...person, age: 31 }; // Update age property
   ```

7. **Classes and Inheritance:**
   ES6 introduced a class syntax to create constructor functions and support inheritance.

   ```javascript
   class Person {
     constructor(name, age) {
       this.name = name;
       this.age = age;
     }

     sayHello() {
       console.log(`Hello, my name is ${this.name} and I am ${this.age} years old.`);
     }
   }

   class Employee extends Person {
     constructor(name, age, job) {
       super(name, age);
       this.job = job;
     }
   }
   ```

8. **Promises:**
   Promises provide a more elegant way to handle asynchronous operations.

   ```javascript
   function fetchData() {
     return new Promise((resolve, reject) => {
       setTimeout(() => {
         resolve("Data received!");
       }, 2000);
     });
   }

   fetchData()
     .then((data) => console.log(data))
     .catch((error) => console.error(error));
   ```

9. **Async/Await:**
   Async/Await simplifies asynchronous code by allowing it to look more synchronous.

   ```javascript
   function fetchData() {
     return new Promise((resolve, reject) => {
       setTimeout(() => {
         resolve("Data received!");
       }, 2000);
     });
   }

   async function getData() {
     try {
       const data = await fetchData();
       console.log(data);
     } catch (error) {
       console.error(error);
     }
   }

   getData();
   ```

These are just some of the essential features introduced in ES6. ES6 and subsequent ECMAScript versions have brought many more enhancements to the language, making JavaScript more expressive and powerful.

## ECMASCRIPT 2016 (ES7)

ES7, also known as ECMAScript 2016, introduced fewer features compared to ES6 but included some useful additions to the language. Here is a list of the notable features introduced in ES7 along with code examples for each:

1. **Array.prototype.includes():**
   The `includes()` method checks if an array includes a specific element and returns a Boolean value.

   ```javascript
   const numbers = [1, 2, 3, 4, 5];
   console.log(numbers.includes(3)); // Output: true
   console.log(numbers.includes(6)); // Output: false
   ```

2. **Exponentiation Operator (\*\*):**
   The exponentiation operator allows raising a number to a specified power.

   ```javascript
   const squared = 2 ** 2; // 2 raised to the power of 2, Output: 4
   const cubed = 3 ** 3; // 3 raised to the power of 3, Output: 27
   ```

3. **Async Functions in Object Properties:**
   ES7 introduced the ability to use `async` functions directly in object properties.

   ```javascript
   const fetchData = async () => {
     return new Promise((resolve) => {
       setTimeout(() => {
         resolve("Data received!");
       }, 2000);
     });
   };

   const dataFetcher = {
     async getData() {
       const data = await fetchData();
       console.log(data);
     },
   };

   dataFetcher.getData(); // Output: "Data received!" (after 2 seconds)
   ```

4. **String.prototype.padStart() and String.prototype.padEnd():**
   These methods allow padding a string with a specified character to achieve a desired length.

   ```javascript
   const str = "hello";
   console.log(str.padStart(10, "*")); // Output: "*****hello"
   console.log(str.padEnd(10, "*")); // Output: "hello*****"
   ```

5. **Shared Memory and Atomics (Not Supported in All Environments):**
   ES7 introduced features related to low-level shared memory and atomic operations.

   ```javascript
   // Example of SharedArrayBuffer (Not supported in all environments)
   const buffer = new SharedArrayBuffer(16); // 16 bytes shared memory

   // Example of Atomics (Not supported in all environments)
   const view = new Int32Array(buffer);
   Atomics.store(view, 0, 42); // Store 42 in the first position of the array
   ```

Keep in mind that while ES7 introduced these features, not all browsers and environments fully support them. Some features, like Shared Memory and Atomics, may not be available or have limited support in certain contexts. Therefore, it's essential to consider the compatibility of the features with your target environment before using them in production code.

## ECMASCRIPT 2017 (ES8)

ES8, also known as ECMAScript 2017, introduced several useful features that further improved the capabilities of JavaScript. Here is a list of the notable features introduced in ES8 along with code examples for each:


1. **String Padding:**
   ES8 added the `padStart()` and `padEnd()` methods to the `String` prototype, allowing you to pad a string with a specified character to achieve a desired length.

   ```javascript
   const str = "hello";
   console.log(str.padStart(10, "*")); // Output: "*****hello"
   console.log(str.padEnd(10, "*")); // Output: "hello*****"
   ```

2. **Object.values() and Object.entries():**
   The `Object.values()` method returns an array of values from an object's enumerable properties, while `Object.entries()` returns an array of key-value pairs.

   ```javascript
   const person = {
     name: "John",
     age: 30,
     city: "New York",
   };

   console.log(Object.values(person));
   // Output: ["John", 30, "New York"]

   console.log(Object.entries(person));
   // Output: [["name", "John"], ["age", 30], ["city", "New York"]]
   ```

3. **Object.getOwnPropertyDescriptors():**
   The `Object.getOwnPropertyDescriptors()` method returns all property descriptors of an object.

   ```javascript
   const person = {
     name: "John",
     age: 30,
   };

   const descriptors = Object.getOwnPropertyDescriptors(person);
   console.log(descriptors);
   /*
   Output:
   {
     name: { value: 'John', writable: true, enumerable: true, configurable: true },
     age: { value: 30, writable: true, enumerable: true, configurable: true }
   }
   */
   ```

4. **Async Functions with `await` in Regular Functions:**
   ES8 allows using the `await` keyword within regular functions, not just in `async` functions.

   ```javascript
   function fetchData() {
     return new Promise((resolve) => {
       setTimeout(() => {
         resolve("Data received!");
       }, 2000);
     });
   }

   async function getData() {
     const data = await fetchData();
     console.log(data);
   }

   getData(); // Output: "Data received!" (after 2 seconds)
   ```

5. **Shared Memory and Atomics (Atomics.wake() and Atomics.wait()):**
   ES8 introduced additional features related to low-level shared memory and atomic operations.

   ```javascript
   // Example of SharedArrayBuffer (Not supported in all environments)
   const buffer = new SharedArrayBuffer(16); // 16 bytes shared memory

   // Example of Atomics (Not supported in all environments)
   const view = new Int32Array(buffer);
   Atomics.store(view, 0, 42); // Store 42 in the first position of the array
   ```

6. **Object Rest and Spread Properties:**
   ES8 introduced the rest and spread properties for objects, similar to the rest and spread operators for arrays.

   ```javascript
   const person = {
     name: "John",
     age: 30,
     city: "New York",
   };

   const { name, ...rest } = person;
   console.log(name); // Output: "John"
   console.log(rest); // Output: { age: 30, city: "New York" }
   ```

7. **Trailing Commas in Function Parameters Lists and Calls:**
   ES8 allows adding trailing commas in function parameter lists and calls.

   ```javascript
   function add(a, b,) {
     return a + b;
   }

   add(1, 2,); // No error, the trailing comma is allowed
   ```
## ECMAScript 2018 (ES9)
ES9, also known as ECMAScript 2018, introduced several useful features that further improved JavaScript. Here is a list of the notable features introduced in ES9 along with code examples for each:

1. **Asynchronous Iteration (for-await-of):**
   ES9 introduced the ability to use `for-await-of` loops to iterate over asynchronous data.

   ```javascript
   async function getData() {
     const data1 = await fetchDataFromAPI1();
     const data2 = await fetchDataFromAPI2();
     return [data1, data2];
   }

   (async () => {
     for await (const data of getData()) {
       console.log(data);
     }
   })();
   ```

2. **Rest/Spread Properties for Objects:**
   ES9 added support for the rest and spread properties for objects, similar to the rest and spread operators for arrays.

   ```javascript
   const person = { name: "John", age: 30, city: "New York" };

   const { name, ...rest } = person;
   console.log(name); // Output: "John"
   console.log(rest); // Output: { age: 30, city: "New York" }
   ```

3. **Promise.prototype.finally():**
   The `finally()` method allows executing code regardless of whether the Promise is fulfilled or rejected.

   ```javascript
   fetchData()
     .then((data) => console.log(data))
     .catch((error) => console.error(error))
     .finally(() => console.log("Fetching data complete."));
   ```

4. **RegExp Improvements:**
   ES9 introduced enhancements to regular expressions, including named capture groups and the `s` (dotAll) flag.

   ```javascript
   // Named capture groups
   const re = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
   const match = re.exec("2023-07-25");
   console.log(match.groups.year); // Output: "2023"

   // DotAll flag
   const re = /./s;
   console.log(re.test("\n")); // Output: true (dotAll flag matches newline)
   ```

5. **Rest Parameters for Destructured Objects:**
   ES9 introduced the ability to use rest parameters with object destructuring.

   ```javascript
   const person = { name: "John", age: 30, city: "New York" };
   const { name, ...rest } = person;
   console.log(name); // Output: "John"
   console.log(rest); // Output: { age: 30, city: "New York" }
   ```

6. **Updated `Function.prototype.toString()`:**
   ES9 clarified the behavior of `Function.prototype.toString()` for built-in functions.

   ```javascript
   console.log((function () {}).toString()); // Output: "function () {}"
   console.log(Math.max.toString()); // Output: "function max() { [native code] }"
   ```

These are some of the essential features introduced in ES9. As with other ECMAScript versions, the support for these features may vary among different JavaScript environments and browsers. However, modern JavaScript environments generally provide support for most of the features introduced in ES9 and beyond.

## ECMAScript 2019 ( ES10 )
ES10, also known as ECMAScript 2019, introduced several new features and improvements to JavaScript. Here is a list of the notable features introduced in ES10 along with code examples for each:

1. **Array.prototype.flat() and Array.prototype.flatMap():**
   The `flat()` method flattens nested arrays, and `flatMap()` both flattens and maps elements using a callback function.

   ```javascript
   const nestedArray = [1, [2, 3], [4, [5]]];
   const flatArray = nestedArray.flat();
   console.log(flatArray); // Output: [1, 2, 3, 4, [5]]

   const numbers = [1, 2, 3];
   const doubledArray = numbers.flatMap((num) => [num, num * 2]);
   console.log(doubledArray); // Output: [1, 2, 2, 4, 3, 6]
   ```

2. **String.prototype.trimStart() and String.prototype.trimEnd():**
   These methods trim whitespace from the beginning (`trimStart()`) and end (`trimEnd()`) of a string.

   ```javascript
   const str = "   Hello, World!   ";
   console.log(str.trimStart()); // Output: "Hello, World!   "
   console.log(str.trimEnd()); // Output: "   Hello, World!"
   ```

3. **Optional Catch Binding:**
   ES10 introduced the ability to use an optional catch binding (underscore `_`) when you don't need the error object.

   ```javascript
   try {
     // Code that may throw an error
   } catch (_) {
     console.log("Error occurred, but not handling the error object.");
   }
   ```

4. **Object.fromEntries():**
   The `Object.fromEntries()` method transforms a list of key-value pairs into an object.

   ```javascript
   const entries = [
     ["name", "John"],
     ["age", 30],
     ["city", "New York"],
   ];

   const person = Object.fromEntries(entries);
   console.log(person); // Output: { name: "John", age: 30, city: "New York" }
   ```

5. **Symbol.prototype.description:**
   The `description` property allows getting the description of a symbol.

   ```javascript
   const mySymbol = Symbol("My Symbol");
   console.log(mySymbol.description); // Output: "My Symbol"
   ```

6. **BigInt Data Type:**
   ES10 introduced the `BigInt` data type, allowing representing integers of arbitrary precision.

   ```javascript
   const bigIntNumber = 9007199254740991n; // Note the 'n' suffix for BigInt
   console.log(bigIntNumber); // Output: 9007199254740991n

   const result = bigIntNumber + 1n;
   console.log(result); // Output: 9007199254740992n
   ```

7. **globalThis Object:**
   The `globalThis` object provides a standard way to access the global object, regardless of the environment (e.g., browser, Node.js, web workers).

   ```javascript
   console.log(globalThis === window); // Output: true (in a browser)
   console.log(globalThis === global); // Output: true (in Node.js)
   ```

These are some of the significant features introduced in ES10. As with other ECMAScript versions, the support for these features may vary among different JavaScript environments and browsers. However, modern JavaScript environments generally provide support for most of the features introduced in ES10 and beyond.

## ECMAScript 2020 ( ES11 )
ES11, also known as ECMAScript 2020, introduced several new features and improvements to JavaScript. Here is a list of the notable features introduced in ES11 along with code examples for each:

1. **BigInt:**
   ES11 enhanced the `BigInt` data type to allow the use of BigInt in more situations, such as with numeric literals and in operations with `Math` functions.

   ```javascript
   const bigIntNumber = 9007199254740991n;
   console.log(bigIntNumber); // Output: 9007199254740991n

   const result = bigIntNumber + 1n;
   console.log(result); // Output: 9007199254740992n

   // Use BigInt with numeric literals and Math functions
   const bigIntLiteral = 10n;
   const sum = bigIntLiteral + BigInt(20);
   const max = BigInt(Math.max(10, 20));
   console.log(sum); // Output: 30n
   console.log(max); // Output: 20n
   ```

2. **Dynamic Import:**
   The `import()` function allows dynamic importing of modules, enabling code-splitting and loading modules only when needed.

   ```javascript
   // Old way: Import module at the beginning
   // import { fetchData } from "./api";

   // Dynamic import: Import module on demand
   const fetchData = import("./api").then((module) => module.fetchData);

   fetchData().then((data) => console.log(data));
   ```

3. **Promise.allSettled():**
   The `Promise.allSettled()` method returns a promise that resolves after all the given promises have settled, regardless of whether they were fulfilled or rejected.

   ```javascript
   const promises = [
     Promise.resolve("Fulfilled"),
     Promise.reject("Rejected"),
   ];

   Promise.allSettled(promises)
     .then((results) => console.log(results))
     .catch((error) => console.error(error));
   ```

4. **String.prototype.matchAll():**
   The `matchAll()` method returns an iterator that yields all matches of a regular expression in a string.

   ```javascript
   const str = "hello world";
   const regex = /\w+/g;
   const matches = str.matchAll(regex);

   for (const match of matches) {
     console.log(match[0]);
   }
   // Output:
   // "hello"
   // "world"
   ```

5. **Optional Chaining (?.) and Nullish Coalescing (??):**
   Optional chaining and nullish coalescing provide safer and concise ways to handle optional properties and nullish values.

   ```javascript
   const user = {
     name: "John",
     age: 30,
   };

   // Optional chaining
   const city = user?.address?.city; // No error if address or city is undefined

   // Nullish coalescing
   const defaultName = user.name ?? "Anonymous"; // Use default value if name is null or undefined
   ```

6. **globalThis (Standardized):**
   The `globalThis` object provides a standard way to access the global object, regardless of the environment (e.g., browser, Node.js, web workers).

   ```javascript
   console.log(globalThis === window); // Output: true (in a browser)
   console.log(globalThis === global); // Output: true (in Node.js)
   ```

These are some of the significant features introduced in ES11. As with other ECMAScript versions, the support for these features may vary among different JavaScript environments and browsers. However, modern JavaScript environments generally provide support for most of the features introduced in ES11 and beyond.

## ECMAScript 2021 ( ES12 )
ES12, also known as ECMAScript 2021, introduced several new features and improvements to JavaScript. Here is a list of the notable features introduced in ES12 along with code examples for each:

1. **String.prototype.replaceAll():**
   The `replaceAll()` method replaces all occurrences of a specified string with another string.

   ```javascript
   const message = "Hello, World!";
   const updatedMessage = message.replaceAll("l", "x");
   console.log(updatedMessage); // Output: "Hexxo, Worxd!"
   ```

2. **Numeric Separators:**
   Numeric separators allow adding underscores (_) to improve the readability of numeric literals.

   ```javascript
   const largeNumber = 1_000_000;
   const binaryNumber = 0b1010_0010;
   const hexNumber = 0x1a_b3_f7;
   console.log(largeNumber); // Output: 1000000
   console.log(binaryNumber); // Output: 162
   console.log(hexNumber); // Output: 1090071
   ```

3. **Promise.any():**
   The `Promise.any()` method returns a promise that resolves with the value of the first fulfilled promise in the iterable. It rejects if all promises are rejected.

   ```javascript
   const promises = [
     Promise.reject("Rejected 1"),
     Promise.resolve("Fulfilled"),
     Promise.reject("Rejected 2"),
   ];

   Promise.any(promises)
     .then((result) => console.log(result))
     .catch((error) => console.error(error));
   ```

4. **Logical Assignment Operators (||=, &&=, ??=):**
   The logical assignment operators combine logical operations and assignment in a concise manner.

   ```javascript
   let x = 10;
   x ||= 20; // Equivalent to x = x || 20
   console.log(x); // Output: 10

   let y = undefined;
   y ??= 30; // Equivalent to y = y ?? 30
   console.log(y); // Output: 30
   ```

5. **String.prototype.trimStart() and String.prototype.trimEnd():**
   The `trimStart()` and `trimEnd()` methods trim whitespace from the beginning and end of a string, respectively. They were previously introduced in ES10 but became standardized in ES12.

   ```javascript
   const str = "   Hello, World!   ";
   console.log(str.trimStart()); // Output: "Hello, World!   "
   console.log(str.trimEnd()); // Output: "   Hello, World!"
   ```

6. **AggregateError:**
   The `AggregateError` class is a new built-in error type that aggregates multiple errors into a single error.

   ```javascript
   const error1 = new Error("Error 1");
   const error2 = new Error("Error 2");

   const aggregateError = new AggregateError([error1, error2], "Multiple Errors");
   console.log(aggregateError.errors); // Output: [Error: Error 1, Error: Error 2]
   console.log(aggregateError.message); // Output: "Multiple Errors"
   ```

7. **WeakRef and FinalizationRegistry:**
   These new classes enable weak references to objects and help developers manage cleanup tasks for those objects.

   ```javascript
   let obj = { name: "John" };
   const weakRef = new WeakRef(obj);

   obj = null; // The object is eligible for garbage collection

   // Access the weakly referenced object
   console.log(weakRef.deref()); // Output: { name: "John" }
   ```

These are some of the significant features introduced in ES12. As with other ECMAScript versions, the support for these features may vary among different JavaScript environments and browsers. However, modern JavaScript environments generally provide support for most of the features introduced in ES12 and beyond.

## ECMAScript 2022 ( ES13 )

### 1. Class Field Declarations
In the new ECMAScript 2022, we can define the class field declarations as mentioned below. As we can see, now we can directly intialize the property's default value. Now we don't need a constructor for that.

```javascript
//NEW ECMAScript 2022
class User1 {
  firstName = 'Core';
  middleName = 'Knowledge';
  lastName = 'Sharing';
}
const user1 = new User1();
console.log(user1.firstName); // Core
console.log(user1.lastName); // Sharing

//ECMAScript 2021 OR Before ECMAScript 2022
class User2 {
 constructor() {
    this.firstName = 'Core';
    this.middleName = 'Knowledge';
    this.lastName = 'Sharing';
 }

  firstName;
  middleName;
  lastName;
}
const user2 = new User2();
console.log(user2.firstName); // Core
console.log(user2.lastName); // Sharing

```

### 2. Private Methods and Fields
In the new ECMAScript 2022, we can define private fields and members to a class by prefixing them with the hashtag (#) symbol. If we try to access this outside the class, it will throw an error, as mentioned below In older versions, we were able to access and modify the private variable outside the class.

```javascript
//NEW ECMAScript 2022
class Person1 {
  #firstName = 'Ankush';
  #lastName = 'Agnihotri';
  get name() {
    return `${this.#firstName} ${this.#lastName}`;
  }
}
const person1 = new Person1();
console.log(person1.name);
// SyntaxError: Private field '#firstName' must be
// declared in an enclosing class
console.log(person1.#firstName);
console.log(person1.#lastName);

//ECMAScript 2021
class Person2 {
  _firstName = 'Core';
  _lastName = 'Knowledge Sharing';
  get name() {
    return `${this._firstName} ${this._lastName}`;
  }
}
const person2 = new Person2();
console.log(person2.name); // Core Knowledge Sharing
// Members intended to be private can still be accessed
// from outside the class
console.log(person2._firstName); // Core
console.log(person2._lastName); // Knowledge Sharing
// They can also be modified
person2._firstName = 'Ankush';
person2._lastName = 'Agnihotri';
console.log(person2.name); // Ankush Agnihotri

```

### 3. Await Operator at the Top Level
In the new ECMAScript 2022, we can use await without the async keyword to method. See the below example:

```javascript
//NEW ECMAScript 2022
function setTimeoutAsync(timeout) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve();
    }, timeout);
  });
}
// Waits for timeout - no error thrown
await setTimeoutAsync(3000);

//ECMAScript 2021
// SyntaxError: await is only valid in async functions
await setTimeoutAsync(3000);

```

### 4. Static Class Fields and Static Private Methods
In the new ECMAScript 2022, we can declare static fields and static private methods for a class. Static methods can access other private/public static members in the class using the this keyword, and instance methods can access them using the this.constructor, as mentioned below.

```javascript
class Person {
  static #count = 0;
  static getCount() {
    return this.#count;
  }
  constructor() {
    this.constructor.#incrementCount();
  }
  static #incrementCount() {
    this.#count++;
  }
}
const person1 = new Person();
const person2 = new Person();
console.log(Person.getCount()); // 2

```

### 5. Class static Block
In the new ECMAScript 2022, we can give the definition of static blocks that will be executed only once at the creation of the class. A class can have any number of static {} initialization blocks in its class body in the order they are declared. We can use the super property in a static block to access properties of the super class.

```javascript
class Vehicle {
  static defaultColor = 'blue';
}
class Car extends Vehicle {
  static colors = [];
  static {
    this.colors.push(super.defaultColor, 'red');
  }
  static {
    this.colors.push('green');
  }
}
console.log(Car.colors); // [ 'blue', 'red', 'green' ]

```

### 6. Exist Checks for Private Fields
In the new ECMAScript 2022, we can check the existance of any private field inside the class using an in operator, as shown below.

```javascript
class Car {
  #color;
  hasColor() {
    return #color in this;
  }
}
const car = new Car();
console.log(car.hasColor()); // true;
```

### 7. at() Method for Indexing
In the new ECMAScript 2022, we will use the at() method more benificially for the the nth index of array. See the below example:

```javascript
//NEW ECMAScript 2022

const arr = ['a', 'b', 'c', 'd'];
// 1st element from the end
console.log(arr.at(-1)); // d
// 2nd element from the end
console.log(arr.at(-2)); // c

const str = 'Core Knowledge Sharing';
console.log(str.at(-1)); // g
console.log(str.at(-2)); // n

const typedArray = new Uint8Array([16, 32, 48, 64]);
console.log(typedArray.at(-1)); // 64
console.log(typedArray.at(-2)); // 48


//ECMAScript 2021
const arr = ['a', 'b', 'c', 'd'];
// 1st element from the end
console.log(arr[arr.length - 1]); // d
// 2nd element from the end
console.log(arr[arr.length - 2]); // c

```

### 8. RegExp Match Indices
The new ECMAScript 2022 allows us to specify whether we want the get both the starting and ending indices of the matches of a RegExp object in a given string.

Previously, we could only get the starting index of a regex match in a string.

```javascript

const str = 'sun and moon';
const regex = /and/;
const matchObj = regex.exec(str);


//NEW ECMAScript 2022 Output
// [ 'and', index: 4, input: 'sun and moon', groups: undefined, indices: [ [ 4, 7 ], groups: undefined ] ]
console.log(matchObj);


//ECMAScript 2021 Output
// [ 'and', index: 4, input: 'sun and moon', groups: undefined ]
console.log(matchObj);

```

### 9. Object.hasOwn() Method
In the new ECMAScript 2022, we can use the Object.hasOwn() method to check if an object has a given property. In previous versions, we could check this via the Object.prototype.hasOwnProperty(), but the issue with that is that we can override this method. It will give us a false result, as shown below.

```javascript
const obj = Object.create(null);
obj.color = 'green';
obj.age = 2;
obj.hasOwnProperty = () => false;
console.log(Object.hasOwn(obj, 'color')); // true
console.log(Object.hasOwn(obj, 'name')); // false

console.log(car.hasOwnProperty('age')); // false
console.log(car.hasOwnProperty('name')); // false

```

### 10. Error Cause
In the new ECMAScript 2022, Error objects now have a cause property for specifying the original error that caused the error that is about to be thrown. This helps to add additional information to the error for diagnoses of unexpected behavior(s).

```javascript

function userAction() {
  try {
    apiCallThatCanThrow();
  } catch (err) {
    throw new Error('New error message', { cause: err });
  }
}
try {
  userAction();
} catch (err) {
  console.log(err);
  console.log(`Cause by: ${err.cause}`);
}

```

### 11.  Array Find from Last
In the new ECMAScript 2022, there are two new methods: findLast() and  findLastIndex(). In the old ECMAScript version, we used the find() and findIndex() methods to find the inside array or string.

```javascript

const nums = [7, 14, 3, 8, 10, 9];
const lastEven = nums.findLast((num) => num % 2 === 0);
const lastEvenIndex = nums.findLastIndex((num) => num % 2 === 0);
console.log(lastEven); // 10
console.log(lastEvenIndex); // 4

```