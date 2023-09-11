## 1. useState

### useState: Allows you to add state to a functional component.

```jsx

import React, { useState } from "react";

function UseStateComp() {
  const [count, setCount] = useState(0);

  const addCount = () => {
    setCount((prev) => prev + 1);
  };

  const removeCount = () => {
    setCount((prev) => prev - 1);
  };

  return (
    <div>
      <h1>Count is {count}</h1>
      <button onClick={addCount}>Add 1</button>
      <button onClick={removeCount}>Remove 1</button>
    </div>
  );
}

export default UseStateComp;

```

## 2. useEffect

### useEffect: Enables side effects in functional components, such as data fetching, DOM manipulation, and subscriptions.

`useEffect` is a React hook that allows you to perform side effects in functional components. Side effects may include data fetching, DOM manipulation, or subscribing to external data sources. `useEffect` is similar to lifecycle methods in class components, but it's designed for use in functional components. It takes two arguments: a function that contains the code to run for the side effect and an optional array of dependencies that specify when the effect should run.

Here's a code example demonstrating how to use `useEffect` to fetch data from an API when a component mounts:

```jsx
import React, { useState, useEffect } from 'react';

function DataFetching() {
  const [data, setData] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Define an asynchronous function to fetch data
    async function fetchData() {
      try {
        // Fetch data from an API (e.g., JSONPlaceholder)
        const response = await fetch('https://jsonplaceholder.typicode.com/posts');
        const jsonData = await response.json();

        // Update the component's state with the fetched data
        setData(jsonData);
        setLoading(false); // Set loading to false when data is fetched
      } catch (error) {
        console.error('Error fetching data:', error);
        setLoading(false); // Set loading to false in case of an error
      }
    }

    // Call the fetchData function when the component mounts
    fetchData();
  }, []); // The empty dependency array means this effect runs only once on mount

  return (
    <div>
      <h1>Data Fetching</h1>
      {loading ? (
        <p>Loading...</p>
      ) : (
        <ul>
          {data.map((item) => (
            <li key={item.id}>{item.title}</li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default DataFetching;
```

## 3. useContext

### useContext: Provides access to the context values defined in a higher-level component in the component tree.

1. First, ensure you have React and React DOM installed. If not, you can install them using npm or yarn:

```bash
npm install react react-dom
```

2. Create your React context in a separate file, for example, `MyContext.js`:

```jsx
import React, { createContext, useContext, useState } from 'react';

// Create a context object
const MyContext = createContext();

// Create a context provider component
export function MyProvider({ children }) {
  const [name, setName] = useState('John Doe');

  return (
    <MyContext.Provider value={{ name, setName }}>
      {children}
    </MyContext.Provider>
  );
}

// Create a custom hook to access the context
export function useMyContext() {
  return useContext(MyContext);
}
```

3. In your main application file, wrap your component tree with the `MyProvider`:

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import { MyProvider } from './MyContext'; // Import the context provider

ReactDOM.render(
  <MyProvider>
    <App />
  </MyProvider>,
  document.getElementById('root')
);
```

4. Now, in your actual components, you can use the `useMyContext` hook to access the context:

```jsx
import React from 'react';
import { useMyContext } from './MyContext'; // Import the custom hook

function MyComponent() {
  const { name, setName } = useMyContext();

  return (
    <div>
      <h1>Hello, {name}!</h1>
      <button onClick={() => setName('New Name')}>Change Name</button>
    </div>
  );
}

export default MyComponent;
```

## 4. useRef

`useRef` is a React Hook that provides a way to interact with DOM elements directly or to store mutable values that persist between renders without causing re-renders. It's commonly used for accessing and manipulating DOM elements and for preserving values that should not trigger component re-renders. Here's a code example to demonstrate how to use `useRef`:

```jsx
import React, { useRef, useEffect } from 'react';

function App() {
  // Create a ref for a DOM element
  const myButtonRef = useRef(null);

  // Create a ref for a mutable value
  const countRef = useRef(0);

  // Function to handle a button click
  const handleClick = () => {
    // Access and manipulate the DOM element directly
    if (myButtonRef.current) {
      myButtonRef.current.innerHTML = 'Button Clicked!';
    }

    // Access and update a mutable value
    countRef.current += 1;
    console.log(`Button clicked ${countRef.current} times.`);
  };

  // Use useEffect to run code after render
  useEffect(() => {
    // Focus the button element on mount
    if (myButtonRef.current) {
      myButtonRef.current.focus();
    }
  }, []);

  return (
    <div>
      <h1>useRef Example</h1>
      <button ref={myButtonRef} onClick={handleClick}>
        Click me!
      </button>
      <p>Click count: {countRef.current}</p>
    </div>
  );
}

export default App;
```

directly updating the countRef.current value won't trigger a re-render of the component to reflect the updated value in the UI because useRef doesn't trigger re-renders when its value changes. To display the updated count in the UI, you should use useState or useReducer to manage the state.

## 5. useReducer

`useReducer` is another React Hook that is used for state management, especially when you have complex state logic that involves multiple sub-values or when the next state depends on the previous one. It is similar to `useState`, but it offers more control over state updates, making it suitable for managing more complex state transitions.

Here's how you can use `useReducer` with a code example:

```jsx
import React, { useReducer } from 'react';

// Reducer function that takes the current state and an action and returns the new state
const counterReducer = (state, action) => {
  switch (action.type) {
    case 'INCREMENT':
      return { count: state.count + 1 };
    case 'DECREMENT':
      return { count: state.count - 1 };
    case 'RESET':
      return { count: 0 };
    default:
      return state;
  }
};

function Counter() {
  // Initialize state using useReducer
  const [state, dispatch] = useReducer(counterReducer, { count: 0 });

  return (
    <div>
      <h1>Counter</h1>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'INCREMENT' })}>Increment</button>
      <button onClick={() => dispatch({ type: 'DECREMENT' })}>Decrement</button>
      <button onClick={() => dispatch({ type: 'RESET' })}>Reset</button>
    </div>
  );
}

export default Counter;
```

In this example:

1. We define a reducer function `counterReducer` that takes the current state and an action object as parameters and returns the new state based on the action type.

2. Inside the `Counter` component, we use the `useReducer` hook to initialize the state. We pass the `counterReducer` function as the first argument and an initial state object (`{ count: 0 }`) as the second argument.

3. In the JSX, we display the current count from the state using `state.count`. We also have three buttons that dispatch different actions when clicked: "Increment," "Decrement," and "Reset." Each button calls `dispatch` with an action object containing a `type` property, which is used by the reducer to determine how to update the state.

When a button is clicked, the `counterReducer` function is called with the current state and the action, and it returns the new state. React then re-renders the component with the updated state, reflecting the changes in the UI.

`useReducer` is particularly useful when you have more complex state updates or when the state logic depends on the previous state. It allows you to centralize state transitions and makes it easier to test and reason about state changes in your application.

## 6. useCallback

## 7. useMemo

## 8. Create a class component with state and lifecycle methods.

## 9. Props and State:

Explain the difference between props and state.
Build a component that receives props and updates its state based on user interactions.

## 10. Component Communication:

Implement parent-child communication using props.
Demonstrate how to use context for global state management.

## 11. Hooks:

Convert a class component to a functional component using hooks.
Use the useState and useEffect hooks to manage state and side effects.

## 12. Conditional Rendering:

Render a component conditionally based on a boolean value or user authentication.

## 13. Mapping and Lists:

Render a list of items using map and unique keys.
Add delete functionality to remove items from a list.

## 14. Forms and Controlled Components:

Create a controlled form component that updates state as the user types.
Validate form input and show error messages.

## 15. Event Handling:

Handle events like clicks, input changes, and form submissions.
Demonstrate event delegation and event bubbling.

## 16. Routing:

Set up routing using a library like React Router.
Create a multi-page application with navigation.

## 17. Redux or State Management:

Integrate Redux or another state management library.
Implement actions, reducers, and selectors.

## 18. Higher-Order Components (HOCs):

Create a higher-order component for reusable logic.
Explain the benefits and use cases of HOCs.

## 19. Context API:

Use the Context API for state management in a complex application.
Discuss when to use context vs. other state management solutions.

## 20. Error Handling:

Implement error boundaries to catch and handle errors in React components.
Discuss best practices for error handling.

## 21. Lifecycle Methods:

Explain the lifecycle methods in class components.
Use componentDidMount and componentWillUnmount for side effects.

## 22. Lazy Loading and Suspense:

Implement code-splitting and lazy loading of components.
Demonstrate how Suspense works with React.lazy and ErrorBoundary.

## 23. Contextual Component Styling:

Style components using CSS-in-JS libraries like styled-components or Emotion.
Discuss the benefits of styled-components.

## 24. Testing:

Write unit tests for React components using testing libraries like Jest and React Testing Library.
Test component interactions and asynchronous behavior.

## 25. Optimization:

Optimize component rendering with shouldComponentUpdate, memo, or PureComponent.
Discuss techniques for optimizing React applications.

## 26. Integration with APIs:

Fetch data from an API and display it in a React component.
Handle API errors and loading states.

## 27. Authentication and Authorization:

Implement user authentication and authorization in a React application.
Secure routes and components based on user roles.

## 28. Server-Side Rendering (SSR):

Explain the benefits of SSR and how to implement it in a React application.
Set up server-side rendering using Next.js or another framework.

## 29. Performance Optimization:

Identify performance bottlenecks in a React application and suggest improvements.
Use tools like React DevTools and Lighthouse for profiling.

## 30. Context API or Redux Middleware:

Create custom middleware for handling actions in Redux.
Use context API middleware for global state management.

## 31. Animation and Transitions:

Implement animations and transitions in React components using libraries like React Spring or CSS transitions.