Functional programming is a paradigm in software development where programs are built by composing pure functions. In JavaScript, functional programming can be achieved using various techniques and concepts. Here are some of the main concepts of functional programming in JavaScript with examples:

### 1. Pure Functions:
Pure functions are functions that always produce the same output for the same input and have no side effects. They don't modify any external state or variables and are predictable and easy to test.

Example of a pure function:
```javascript
// Pure function
function add(a, b) {
  return a + b;
}

// Impure function - modifies external state
let result = 0;
function impureAdd(a, b) {
  result = a + b;
}
```

### 2. Immutability:
In functional programming, data is immutable, meaning it cannot be changed once created. Instead of modifying existing data, new data is created with desired changes.

Example of immutability:
```javascript
const originalArray = [1, 2, 3];

// Immutably adding a new element to the array
const newArray = [...originalArray, 4];
```

### 3. Higher-order functions:
Higher-order functions are functions that can take other functions as arguments or return functions as their results.

Example of higher-order function:
```javascript
// Higher-order function taking a function as an argument
function map(arr, transformFunction) {
  const result = [];
  for (let item of arr) {
    result.push(transformFunction(item));
  }
  return result;
}

const numbers = [1, 2, 3];
const doubled = map(numbers, (x) => x * 2);
// doubled will be [2, 4, 6]
```

### 4. Function Composition:
Function composition is the process of combining two or more functions to produce a new function.

Example of function composition:
```javascript
function add(a) {
  return a + 1;
}

function multiplyByTwo(b) {
  return b * 2;
}

const composedFunction = (x) => multiplyByTwo(add(x));

console.log(composedFunction(5)); // Output: 12 (5 + 1 = 6, 6 * 2 = 12)
```

### 5. Recursion:
Recursion is a technique where a function calls itself to solve a problem.

Example of recursion:
```javascript
function factorial(n) {
  if (n === 0 || n === 1) {
    return 1;
  } else {
    return n * factorial(n - 1);
  }
}

console.log(factorial(5)); // Output: 120 (5 * 4 * 3 * 2 * 1)
```

### 6. Closures:
Closures are functions that remember the environment in which they were created, even after the outer function has finished executing.

Example of closure:
```javascript
function createCounter() {
  let count = 0;
  return function () {
    return count++;
  };
}

const counter = createCounter();
console.log(counter()); // Output: 0
console.log(counter()); // Output: 1
console.log(counter()); // Output: 2
```


### How can you implement a memoization technique in functional programming to optimize recursive functions?

**Answer:** Memoization is a technique of caching the results of expensive function calls to avoid redundant calculations. In functional programming, you can use closures and higher-order functions to achieve memoization.

Example using closure:
```javascript
function memoize(func) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      return cache.get(key);
    } else {
      const result = func(...args);
      cache.set(key, result);
      return result;
    }
  };
}

// Recursive function to calculate factorial
const factorial = memoize((n) => {
  if (n === 0 || n === 1) {
    return 1;
  } else {
    return n * factorial(n - 1);
  }
});

console.log(factorial(5)); // Output: 120
console.log(factorial(6)); // Output: 720 (Result retrieved from cache)
```

### How do you handle errors in functional programming without using traditional try-catch blocks?

**Answer:** In functional programming, error handling can be done using either the `Either` or `Maybe` monads. The `Either` monad represents a value that can be either a success (Right) or a failure (Left), while the `Maybe` monad represents a value that can be either a valid value (Just) or null/undefined (Nothing).

Example using `Either` monad:
```javascript
const { Either, Left, Right } = require('ramda-fantasy');

function divide(a, b) {
  if (b === 0) {
    return Left('Division by zero is not allowed.');
  } else {
    return Right(a / b);
  }
}

const result1 = divide(10, 2);
console.log(result1); // Output: Right(5)

const result2 = divide(10, 0);
console.log(result2); // Output: Left('Division by zero is not allowed.')
```

### How can you compose multiple asynchronous functions in JavaScript using functional programming techniques?

**Answer:** You can use higher-order functions like `map`, `reduce`, or `Promise.all` to compose multiple asynchronous functions.

Example using `Promise.all`:
```javascript
function fetchUserData(userId) {
  return new Promise((resolve, reject) => {
    // Simulating asynchronous API call
    setTimeout(() => {
      const userData = { id: userId, name: 'John Doe', age: 30 };
      resolve(userData);
    }, 1000);
  });
}

function fetchUserPosts(userId) {
  return new Promise((resolve, reject) => {
    // Simulating asynchronous API call
    setTimeout(() => {
      const posts = [
        { id: 1, title: 'Post 1', content: 'Content 1' },
        { id: 2, title: 'Post 2', content: 'Content 2' },
      ];
      resolve(posts);
    }, 1500);
  });
}

Promise.all([fetchUserData(123), fetchUserPosts(123)])
  .then(([userData, userPosts]) => {
    console.log(userData);
    console.log(userPosts);
  })
  .catch((error) => console.error(error));
```

###  How do you implement a custom curry function in JavaScript?

**Answer:** A curry function allows you to transform a function with multiple arguments into a series of nested functions, each taking a single argument.

Example of a custom curry function:
```javascript
function customCurry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn(...args);
    } else {
      return function (...moreArgs) {
        return curried(...args, ...moreArgs);
      };
    }
  };
}

function add(a, b, c) {
  return a + b + c;
}

const curriedAdd = customCurry(add);
console.log(curriedAdd(1)(2)(3)); // Output: 6
console.log(curriedAdd(1, 2)(3)); // Output: 6
console.log(curriedAdd(1, 2, 3)); // Output: 6
```

### Partial application vs currying

Partial application and currying are both techniques used in functional programming to transform functions with multiple arguments into functions with fewer arguments. However, they are different in their approach and usage.

**Partial Application:**
Partial application is the process of fixing a certain number of arguments of a function, producing a new function with fewer arguments. It allows you to create a new function by pre-filling some of the parameters of the original function.

**Example of Partial Application:**
```javascript
function multiply(a, b) {
  return a * b;
}

// Partially applying the multiply function with the first argument fixed as 2
const double = multiply.bind(null, 2);

console.log(double(5)); // Output: 10 (2 * 5)
console.log(double(7)); // Output: 14 (2 * 7)
```

In this example, we use the `bind` method to partially apply the `multiply` function with the first argument set to `2`. This creates a new function called `double` that takes a single argument and multiplies it by `2`.

**Currying:**
Currying is the process of transforming a function that takes multiple arguments into a series of functions that take one argument each. It returns a new function for each argument, and each returned function expects the next argument in the sequence until all arguments are provided.

**Example of Currying:**
```javascript
function add(a, b, c) {
  return a + b + c;
}

// Currying the add function
function curriedAdd(a) {
  return function (b) {
    return function (c) {
      return add(a, b, c);
    };
  };
}

console.log(curriedAdd(1)(2)(3)); // Output: 6 (1 + 2 + 3)
```

In this example, we manually curry the `add` function by creating nested functions `curriedAdd`, `b` and `c`, each taking one argument and returning the next function until all three arguments are provided, and then the final addition is performed.

**Comparison:**
The main difference between partial application and currying lies in how the arguments are provided:

- Partial application fixes some arguments of the original function, producing a new function with fewer arguments, but you need to specify the remaining arguments when calling the new function.

- Currying transforms a function with multiple arguments into a series of functions, each taking one argument, and you can call each function successively with one argument until all arguments are provided.

Both techniques are useful depending on the use case and can lead to more reusable and composable code in functional programming.

### Inheritance vs composition
Inheritance and composition are two different approaches for structuring and reusing code in object-oriented programming. Both approaches have their own advantages and use cases. Let's explore each of them:

**1. Inheritance:**
Inheritance is a mechanism where a class (subclass) inherits properties and behaviors from another class (superclass). The subclass can extend or override the behavior of the superclass. This is achieved through the "is-a" relationship, where the subclass is a specialized version of the superclass.

**Example of Inheritance:**
```javascript
class Animal {
  constructor(name) {
    this.name = name;
  }

  speak() {
    return 'Animal sound';
  }
}

class Dog extends Animal {
  constructor(name) {
    super(name);
  }

  speak() {
    return 'Woof!';
  }
}

const dog = new Dog('Buddy');
console.log(dog.name); // Output: "Buddy"
console.log(dog.speak()); // Output: "Woof!"
```

**Pros of Inheritance:**
- It allows code reuse, as subclasses inherit behaviors and properties from the superclass.
- It follows the "is-a" relationship, which can provide a clear and intuitive design.

**Cons of Inheritance:**
- It can lead to a tight coupling between classes, making the code less flexible and harder to maintain.
- Inheritance hierarchies can become complex and difficult to manage.

**2. Composition:**
Composition is a mechanism where a class (composed class) contains instances of other classes (component classes) as members. Instead of extending behavior through inheritance, a class delegates functionality to the component classes it contains. This is achieved through the "has-a" relationship, where the composed class has components that provide specific functionalities.

**Example of Composition:**
```javascript
class Engine {
  start() {
    return 'Engine starting...';
  }
}

class Car {
  constructor() {
    this.engine = new Engine();
  }

  startCar() {
    return this.engine.start();
  }
}

const myCar = new Car();
console.log(myCar.startCar()); // Output: "Engine starting..."
```

**Pros of Composition:**
- It allows code reuse through smaller, more focused classes (components).
- It avoids the complexity and tight coupling often associated with inheritance hierarchies.
- It promotes better separation of concerns and modularity in the codebase.

**Cons of Composition:**
- While composition provides better flexibility, it might lead to an increase in the number of classes, which can be overwhelming in some cases.

**Choosing Between Inheritance and Composition:**
The choice between inheritance and composition depends on the specific requirements of your application and the relationships between classes. In general:

- Use inheritance when you have a clear "is-a" relationship between classes, and the subclass is a specialized version of the superclass.
- Use composition when you have a "has-a" relationship, and you want to build complex objects by combining smaller, more focused components.

It's essential to strike a balance between code reuse, flexibility, and maintainability when designing your object-oriented code. In many cases, a combination of both inheritance and composition can lead to an effective and well-structured design.