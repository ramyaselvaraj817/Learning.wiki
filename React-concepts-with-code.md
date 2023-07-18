sample code with explanations for some of the commonly used React hooks:

1. **useState**:
```jsx
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(count + 1);
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>Increment</button>
    </div>
  );
}
```
Explanation: The `useState` hook allows you to add state to functional components. In the example above, `count` is the state variable, and `setCount` is the function used to update the state. Clicking the "Increment" button increases the count by 1.

2. **useEffect**:
```jsx
import React, { useState, useEffect } from 'react';

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(seconds => seconds + 1);
    }, 1000);

    return () => {
      clearInterval(interval);
    };
  }, []);

  return (
    <div>
      <p>Seconds: {seconds}</p>
    </div>
  );
}
```
Explanation: The `useEffect` hook allows you to perform side effects in functional components. In the example above, a timer is implemented by using `setInterval` inside the effect. The effect runs only once (thanks to the empty dependency array `[]`), and the cleanup function returned by the effect clears the interval.

3. **useRef**:
```jsx
import React, { useRef } from 'react';

function InputFocus() {
  const inputRef = useRef(null);

  const handleClick = () => {
    inputRef.current.focus();
  };

  return (
    <div>
      <input ref={inputRef} type="text" />
      <button onClick={handleClick}>Focus Input</button>
    </div>
  );
}
```
Explanation: The `useRef` hook allows you to create a mutable ref object that persists across renders. In the example above, the `inputRef` is used to get a reference to the input element. Clicking the "Focus Input" button triggers the `handleClick` function, which focuses the input element.

4. **useContext**:
```jsx
import React, { useContext } from 'react';

const ThemeContext = React.createContext('light');

function ThemeButton() {
  const theme = useContext(ThemeContext);

  return (
    <button style={{ background: theme }}>
      Theme Button
    </button>
  );
}
```
Explanation: The `useContext` hook allows you to access the value provided by the nearest `Context.Provider` in the component tree. In the example above, the `theme` value from the `ThemeContext` is retrieved using `useContext` and used to set the background color of the button.

5. **useMemo**:
```jsx
import React, { useMemo } from 'react';

function ExpensiveCalculation({ number }) {
  const result = useMemo(() => {
    // Perform expensive calculation here
    // ...
    return number * 2;
  }, [number]);

  return <p>Result: {result}</p>;
}
```
Explanation: The `useMemo` hook allows you to memoize the result of a function, avoiding unnecessary recalculations. In the example above, the result of an expensive calculation (multiplying `number` by 2) is memoized. The calculation is performed only when `number` changes.

6. **useCallback**:
```jsx
import React, { useState, useCallback } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  const increment = useCallback(() => {
    setCount(count + 1);
  }, [count]);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>Increment</button>
    </div>
  );
}
```
Explanation: The `useCallback` hook is used to memoize a function, preventing unnecessary re-creation of the function on every render. In the example above, the `increment` function is memoized with a dependency array containing `count`. The `increment` function only changes when `count` changes.

These are just a few examples of React hooks. There are more hooks available, such as `useReducer`, `useContext`, `useLayoutEffect`, `useDebugValue`, and many others. Each hook serves a specific purpose and helps with different aspects of developing React applications.