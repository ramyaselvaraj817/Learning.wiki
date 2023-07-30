## Object Oriented Programming

### **1. Objects and Classes:**
   In JavaScript, objects are instances of classes, and classes serve as blueprints for creating objects. Classes can be defined using constructor functions or ES6 classes.

   **Example:**
   Using ES6 class to define a class and create objects:
   ```javascript
   class Person {
     constructor(name, age) {
       this.name = name;
       this.age = age;
     }

     sayHello() {
       console.log(`Hello, my name is ${this.name} and I'm ${this.age} years old.`);
     }
   }

   const john = new Person("John Doe", 30);
   john.sayHello(); // Output: Hello, my name is John Doe and I'm 30 years old.
   ```

### **2. Constructor Functions:**
   Constructor functions are used to create objects with specific properties and methods. They use the `new` keyword to instantiate new objects.

   **Example:**
   Using a constructor function to define a class and create objects:
   ```javascript
   function Car(make, model) {
     this.make = make;
     this.model = model;
   }

   Car.prototype.drive = function () {
     console.log(`Driving the ${this.make} ${this.model}.`);
   };

   const myCar = new Car("Toyota", "Camry");
   myCar.drive(); // Output: Driving the Toyota Camry.
   ```

### **3. Properties and Methods:**
   Properties are attributes that store data, and methods are functions that define an object's behavior.

   **Example:**
   Properties and methods are demonstrated in the above examples. `name`, `age`, `make`, `model` are properties, and `sayHello()` and `drive()` are methods.

### **4. Encapsulation:**
   Encapsulation is the bundling of data and methods within an object to hide the internal implementation details from the outside world.

   **Example:**
   Using a constructor function to achieve encapsulation:
   ```javascript
   function Counter() {
     let count = 0;

     this.increment = function () {
       count++;
     };

     this.getCount = function () {
       return count;
     };
   }

   const counter = new Counter();
   counter.increment();
   console.log(counter.getCount()); // Output: 1
   ```

### **5. Inheritance:**
   Inheritance allows objects to inherit properties and methods from other objects, promoting code reuse and hierarchy.

   **Example:**
   Using prototype inheritance to implement inheritance:
   ```javascript
   function Animal(name) {
     this.name = name;
   }

   Animal.prototype.sayName = function () {
     console.log(`My name is ${this.name}.`);
   };

   function Dog(name, breed) {
     Animal.call(this, name);
     this.breed = breed;
   }

   Dog.prototype = Object.create(Animal.prototype);
   Dog.prototype.constructor = Dog;

   Dog.prototype.sayBreed = function () {
     console.log(`I am a ${this.breed} dog.`);
   };

   const dog = new Dog("Buddy", "Labrador");
   dog.sayName();  // Output: My name is Buddy.
   dog.sayBreed(); // Output: I am a Labrador dog.
   ```

### Class inheritance
In JavaScript, class inheritance allows one class (called the subclass or derived class) to inherit properties and methods from another class (called the superclass or base class). This is achieved using the `extends` keyword, and the subclass can access the properties and methods of the superclass through its prototype chain.

Let's illustrate class inheritance in JavaScript with an example:

```javascript
// Superclass (Base class)
class Animal {
  constructor(name) {
    this.name = name;
  }

  eat() {
    console.log(`${this.name} is eating.`);
  }
}

// Subclass (Derived class) inheriting from Animal
class Dog extends Animal {
  constructor(name, breed) {
    super(name); // Call the constructor of the superclass
    this.breed = breed;
  }

  bark() {
    console.log(`Woof! I am a ${this.breed} dog.`);
  }
}

// Creating an instance of the Dog class
const dog = new Dog("Buddy", "Labrador");

// Calling methods of both the subclass and superclass
dog.eat(); // Output: Buddy is eating.
dog.bark(); // Output: Woof! I am a Labrador dog.

console.log(dog.name); // Output: Buddy (inherited from Animal superclass)
console.log(dog.breed); // Output: Labrador
```

In the above example, we have a superclass `Animal` that has a constructor and a method `eat()`. The subclass `Dog` is created using the `extends` keyword, inheriting the properties and methods of the `Animal` class. The `super()` method is used inside the constructor of the subclass to call the constructor of the superclass and initialize the shared properties.

The `Dog` subclass also has its own method `bark()`, which is specific to dogs and not present in the `Animal` class.

When we create an instance of the `Dog` class (e.g., `const dog = new Dog("Buddy", "Labrador");`), we can call both the methods of the subclass (`eat()` and `bark()`) as well as access the properties (`name` inherited from `Animal` and `breed` specific to `Dog`).

Class inheritance in JavaScript allows us to build hierarchical relationships between classes, promoting code reuse and providing an efficient way to model real-world entities and their behaviors.

### **6. Prototype Chain:**
   The prototype chain allows objects to inherit properties and methods from their prototype objects.

   **Example:**
   The prototype chain is demonstrated in the inheritance example above, where `Dog` inherits from `Animal`.

### **7. Polymorphism:**
   Polymorphism allows objects of different classes to be treated as instances of a common superclass.

   **Example:**
   Using polymorphism with interfaces (emulated in JavaScript):
   ```javascript
   class Shape {
     area() {
       return 0;
     }
   }

   class Circle extends Shape {
     constructor(radius) {
       super();
       this.radius = radius;
     }

     area() {
       return Math.PI * this.radius * this.radius;
     }
   }

   class Square extends Shape {
     constructor(side) {
       super();
       this.side = side;
     }

     area() {
       return this.side * this.side;
     }
   }

   function printArea(shape) {
     console.log(`Area: ${shape.area()}`);
   }

   const circle = new Circle(5);
   const square = new Square(4);

   printArea(circle); // Output: Area: 78.53981633974483
   printArea(square); // Output: Area: 16
   ```

### **8. Abstraction:**
   Abstraction involves simplifying complex behavior, exposing only relevant details of an object while hiding unnecessary implementation details.

   **Example:**
   Using abstraction to create a simple car class:
   ```javascript
   class Car {
     constructor(make, model) {
       this.make = make;
       this.model = model;
     }

     drive() {
       console.log(`Driving the ${this.make} ${this.model}.`);
     }
   }

   const myCar = new Car("Toyota", "Camry");
   myCar.drive(); // Output: Driving the Toyota Camry.
   ```

### **9. Composition:**
   Composition is a design principle where an object contains other objects as its properties. It allows creating complex objects by combining simpler ones.

   **Example:**
   ```javascript
   function Engine() {
     this.start = function () {
       console.log("Engine started.");
     };
   }

   function Car(make, model) {
     this.make = make;
     this.model = model;
     this.engine = new Engine();
   }

   const myCar = new Car("Toyota", "Camry");
   myCar.engine.start(); // Output: Engine started.
   ```

### **10. Constructor Chaining:**
   Constructor chaining is the process of calling a constructor function of a parent class from the constructor of a child class, ensuring that both parent and child class setup logic is executed.

   **Example:**
   Achieving constructor chaining in JavaScript using `super()`:
   ```javascript
   class Animal {
     constructor(name) {
       this.name = name;
     }
   }

   class Dog extends Animal {
     constructor(name, breed) {
       super(name); // Calling the constructor of the parent class
       this.breed = breed;
     }
   }

   const dog = new Dog("Buddy", "Labrador");
   console.log(dog.name); // Output: Buddy
   console.log(dog.breed); // Output: Labrador
   ```

### **11. Static Members:**
   Static members (properties and methods) belong to the class itself rather than instances of the class. They can be accessed using the class name and are not specific to any particular instance.

   **Example:**
   Using static method in a class:
   ```javascript
   class MathUtil {
     static square(x) {
       return x * x;
     }
   }

   console.log(MathUtil.square(5)); // Output: 25
   ```

### **12. Factory Pattern:**
   The factory pattern is a creational pattern that provides an interface for creating objects but allows subclasses to alter the type of objects that will be created.

   **Example:**
   Using a factory pattern to create different types of shapes:
   ```javascript
   class Shape {
     draw() {
       console.log("Drawing a shape.");
     }
   }

   class Circle extends Shape {
     draw() {
       console.log("Drawing a circle.");
     }
   }

   class Square extends Shape {
     draw() {
       console.log("Drawing a square.");
     }
   }

   function createShape(type) {
     switch (type) {
       case "circle":
         return new Circle();
       case "square":
         return new Square();
       default:
         return new Shape();
     }
   }

   const circle = createShape("circle");
   const square = createShape("square");

   circle.draw(); // Output: Drawing a circle.
   square.draw(); // Output: Drawing a square.
   ```

### **13. Singleton Pattern:**
   The singleton pattern ensures that a class has only one instance and provides a global point of access to that instance.

   **Example:**
   Creating a singleton Logger class:
   ```javascript
   class Logger {
     constructor() {
       if (!Logger.instance) {
         Logger.instance = this;
       }

       return Logger.instance;
     }

     log(message) {
       console.log(message);
     }
   }

   const logger1 = new Logger();
   const logger2 = new Logger();

   console.log(logger1 === logger2); // Output: true (same instance)
   ```

### **14. Mixin:**
   A mixin is a way to combine multiple objects and functionalities into a single object, allowing for code reuse and composition.

   **Example:**
   Creating a mixin to add logging capabilities to objects:
   ```javascript
   const logMixin = {
     log(message) {
       console.log(message);
     }
   };

   class Car {
     constructor(make, model) {
       this.make = make;
       this.model = model;
     }
   }

   // Mixing the logMixin into the Car class
   Object.assign(Car.prototype, logMixin);

   const myCar = new Car("Toyota", "Camry");
   myCar.log("Car started."); // Output: Car started.
   ```

These examples illustrate various object-oriented programming concepts in JavaScript. Understanding and applying these concepts will enable you to write more organized, scalable, and maintainable code using object-oriented principles in your JavaScript applications.