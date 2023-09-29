# JSON Web token

A JSON Web Token (JWT) is a compact and self-contained way to represent information between two parties securely as a JSON object. JWTs are commonly used for authentication and authorization in web applications. They consist of three parts: a header, a payload, and a signature. Here's an example of how JWTs work, how to generate one, and how to use it in a React project for authentication and authorization.

### Example JWT Structure:

A JWT typically consists of three parts separated by dots:

1. **Header:** Contains information about how the JWT is signed and the algorithm used.

2. **Payload:** Contains claims or statements about the user and additional data.

3. **Signature:** Ensures the token's integrity and authenticity.

### Generating a JWT (Server-Side):

To generate a JWT on the server-side, you typically use a library like `jsonwebtoken` in Node.js. Here's an example of generating a JWT for a user:

```javascript
const jwt = require('jsonwebtoken');

// User data (for example)
const user = {
  id: 123,
  username: 'john_doe',
};

// Secret key (keep this secret, and don't hardcode it)
const secretKey = 'your-secret-key';

// Generate a JWT token
const token = jwt.sign(user, secretKey, { expiresIn: '1h' });

console.log(token);
```

In the above example, we use the `jwt.sign` method to create a JWT token. The `user` object represents the payload, and `secretKey` is used to sign the token. The token will expire in 1 hour (`expiresIn: '1h'`).

### Using JWT in a React Project (Client-Side):

In a React project, you can use JWTs for user authentication and authorization. Here's an example of how to use JWTs:

1. **Storing the JWT Token (Client-Side):**

   After a successful login, store the JWT token in the client-side storage (e.g., local storage) for later use.

   ```javascript
   localStorage.setItem('token', token);
   ```

2. **Making Authenticated Requests (Client-Side):**

   When making authenticated requests to protected routes or APIs, include the JWT token in the Authorization header.

   ```javascript
   fetch('https://api.example.com/protected-resource', {
     method: 'GET',
     headers: {
       Authorization: `Bearer ${localStorage.getItem('token')}`,
     },
   })
     .then((response) => {
       if (response.ok) {
         // Handle successful response
       } else {
         // Handle error response
       }
     })
     .catch((error) => {
       // Handle network or other errors
     });
   ```

3. **Authentication and Authorization (Client-Side):**

   To implement authentication and authorization in your React project, you need to:

   - Verify the JWT token on the server-side to ensure its authenticity and validate the user's identity.
   - Protect specific routes on the client-side, allowing only authenticated users to access them. Libraries like React Router can help with route protection.
   - Authorize users based on their roles or permissions to control access to specific resources or features.

4. **Log Out (Client-Side):**

   When the user logs out, clear the stored JWT token.

   ```javascript
   localStorage.removeItem('token');
   ```

This is a simplified example of using JWTs in a React project for authentication and authorization. In practice, you should follow best practices for security, such as token expiration, secure storage, and proper server-side validation. Additionally, consider using established JWT libraries and tools to handle JWTs securely.

To implement role-based authorization in a React application, you need to retrieve the user's role, store it in a secure way, and then use it to control access to specific routes or components. Here are the steps to achieve this:

**1. Retrieve User Role:**

When a user logs in or their session is initialized, you should retrieve the user's role from a server response or from the JWT token, assuming the role is included there.

```javascript
// Example of retrieving the user role and storing it in the app's state or context
const userRole = 'admin'; // Replace with actual logic to fetch the role
```

**2. Store User Role Securely:**

Store the user's role securely. While there are various ways to store this information in a React app, using a state management library like Redux or React Context is recommended for secure and centralized state management.

Here's an example of using React Context to store the user's role:

```javascript
// UserContext.js

// UserContext.js
import { createContext, useContext, useEffect, useState } from 'react';

const UserContext = createContext();

export const UserProvider = ({ children }) => {
  const [userRole, setUserRole] = useState(null);

  useEffect(() => {
    // Make a GET request to fetch the user role from the server
    // Replace this with your actual API call logic
    fetch('/api/user/role')
      .then((response) => response.json())
      .then((data) => setUserRole(data.role))
      .catch((error) => console.error('Error fetching user role:', error));
  }, []);

  return (
    <UserContext.Provider value={{ userRole }}>
      {children}
    </UserContext.Provider>
  );
};

export const useUser = () => {
  const context = useContext(UserContext);
  if (!context) {
    throw new Error('useUser must be used within a UserProvider');
  }
  return context;
};

```

Wrap your application with the `UserProvider` in your root component to make the user role available to all components.

**3. Use User Role for Role-Based Authorization:**

Create a higher-order component (HOC) or custom component to perform role-based authorization checks. This component will conditionally render authorized content or redirect unauthorized users.

```javascript
// RoleBasedAccess.js
import React from 'react';
import { useUser } from './UserContext';

const RoleBasedAccess = ({ allowedRoles, children }) => {
  const { userRole } = useUser();

  if (!userRole) {
    // Handle the case where user role is not available (e.g., user not logged in)
    return null;
  }

  if (allowedRoles.includes(userRole)) {
    return <>{children}</>;
  } else {
    // Handle unauthorized access (e.g., redirect or display "Access Denied" message)
    return <div>Access Denied</div>;
  }
};

export default RoleBasedAccess;
```

**4. Implement Routing with Authorization:**

You can use a routing library like React Router to handle route-based authorization. Wrap your protected routes with the `RoleBasedAccess` component to control access based on user roles.

```javascript
// App.js
import React from 'react';
import { BrowserRouter as Router, Route, Redirect } from 'react-router-dom';
import { UserProvider } from './UserContext';
import RoleBasedAccess from './RoleBasedAccess';

const AdminPage = () => {
  return <div>Admin Page Content</div>;
};

const UserPage = () => {
  return <div>User Page Content</div>;
};

const App = () => {
  return (
    <UserProvider>
      <Router>
        <Route exact path="/" render={() => <Redirect to="/user" />} />
        <Route path="/admin">
          <RoleBasedAccess allowedRoles={['admin']}>
            <AdminPage />
          </RoleBasedAccess>
        </Route>
        <Route path="/user">
          <RoleBasedAccess allowedRoles={['admin', 'user']}>
            <UserPage />
          </RoleBasedAccess>
        </Route>
      </Router>
    </UserProvider>
  );
};

export default App;
```

In this example, the `RoleBasedAccess` component is used to control access to the `/admin` and `/user` routes based on the user's role.

By following these steps, you can implement role-based authorization in a React application, control access to specific routes or components, and ensure that users can only access content and features appropriate to their roles.

* UseEffect called twice, why?
* Authorization - how to authorize a user for a particular screen
* How do i add headers to every api call -> interceptors

* css 4 boxes at 4 corners
* use of this in regular function, when we need to use this ( use case for regular fn with this )
* performance techniques
* CI / cd jenkins pipeline

## polyfill for map, reduce, forEach

### Map

```jsx
Array.prototype.myMap = function(callbackFn) {
  var arr = [];              
  for (var i = 0; i < this.length; i++) { 
     /* call the callback function for every value of this array and       push the returned value into our resulting array
     */
    arr.push(callbackFn(this[i], i, this));
  }
  return arr;
}

```

### Filter

```jsx

Array.prototype.myFilter = function(callbackFn) {
  var arr = [];     
  for (var i = 0; i < this.length; i++) {
    if (callbackFn.call(this, this[i], i, this)) {
      arr.push(this[i]);
    }
  }
  return arr;
}

```
### Reduce

```jsx

Array.prototype.myReduce= function(callbackFn, initialValue) {
  var accumulator = initialValue;
for (var i = 0; i < this.length; i++) {
    if (accumulator !== undefined) {
      accumulator = callbackFn.call(undefined, accumulator, this[i],   i, this);
    } else {
      accumulator = this[i];
    }
  }
  return accumulator;
}

```

### ForEach

```jsx

Array.prototype.myForEach = function(callbackFn, context) {

  for (var i = 0; i < this.length; i++) { 
     /* call the callback function for every value of this array with the context provided
     */
    callbackFn.call(context, this[i], i, this));
  }
}

```

### call, apply, Bind

In JavaScript, `call`, `apply`, and `bind` are three methods that allow you to manipulate the `this` value of a function and pass arguments in different ways. They are often used for function invocation and context manipulation. Here's an in-depth explanation of each method with multiple examples:

**1. `call` Method:**

The `call` method is used to invoke a function with a specified `this` value and individual arguments. It takes the context (the value of `this`) as its first argument and any additional arguments as separate parameters.

```javascript
function greet(message) {
  console.log(`${message}, ${this.name}`);
}

const person = { name: 'John' };

greet.call(person, 'Hello'); // Output: Hello, John
```

In this example, we use `call` to invoke the `greet` function with the `person` object as the `this` context and pass the message as an argument.

**2. `apply` Method:**

The `apply` method is similar to `call`, but it takes an array-like or iterable object as its second argument, where each element of the array corresponds to an argument of the function.

```javascript
function introduce(age, occupation) {
  console.log(`I'm ${this.name}, ${age} years old, and I work as a ${occupation}.`);
}

const personInfo = [30, 'software engineer'];

introduce.apply(person, personInfo); // Output: I'm John, 30 years old, and I work as a software engineer.
```

In this example, we use `apply` to pass the `personInfo` array as arguments to the `introduce` function.

**3. `bind` Method:**

The `bind` method is used to create a new function with a fixed `this` value and, optionally, pre-set arguments. It doesn't invoke the function immediately but returns a new function that you can call later.

```javascript
function sayHello() {
  console.log(`Hello, ${this.name}`);
}

const person = { name: 'John' };
const greet = sayHello.bind(person);

greet(); // Output: Hello, John
```

In this example, we use `bind` to create a new function `greet` with `person` as the fixed `this` value. When we call `greet()`, it invokes `sayHello` with the `person` context.

**Use Cases and Differences:**

- `call` and `apply` are used for immediate function invocation, with the primary difference being in how arguments are passed.

- `bind` is used for creating a new function with a fixed `this` value and optional pre-set arguments. This is helpful when you want to reuse a function with a specific context.

**Examples:**

Here are more examples to illustrate their usage:

**Using `call` and `apply` with Built-in Functions:**

```javascript
const numbers = [1, 2, 3, 4, 5];

// Find the maximum value in an array using Math.max
const max1 = Math.max.call(null, ...numbers); // Using call
const max2 = Math.max.apply(null, numbers);    // Using apply

console.log(max1); // Output: 5
console.log(max2); // Output: 5
```

**Using `bind` for Event Handlers:**

```javascript
class Button {
  constructor(label) {
    this.label = label;
    this.onClick = this.onClick.bind(this); // Bind the method to the instance
  }

  onClick() {
    console.log(`Button "${this.label}" clicked`);
  }
}

const button1 = new Button('OK');
const button2 = new Button('Cancel');

document.getElementById('ok-button').addEventListener('click', button1.onClick);
document.getElementById('cancel-button').addEventListener('click', button2.onClick);
```

In this example, we bind the `onClick` method to each instance of the `Button` class to ensure it maintains the correct `this` context when used as an event handler.

These methods provide powerful ways to control the execution context and arguments of functions in JavaScript, enhancing code reusability and flexibility.


* react counter component
* useEffect - updates state and dependency array - how to handle this
* security issue with onclick event handler
* newsletters , 
* click event in javascript