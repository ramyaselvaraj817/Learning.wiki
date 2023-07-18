sample code with explanations for some of the commonly used React hooks:

Certainly! Here's an explanation of each React hook with detailed examples:

1. **useState**:
   - Description: useState is used to add state to functional components.
   - Example:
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

   Explanation: In the example above, the `useState` hook is used to add state to the `Counter` component. The `count` state variable is initialized to 0, and the `setCount` function is used to update the state. Clicking the "Increment" button calls the `increment` function, which updates the count by incrementing it.

2. **useEffect**:
   - Description: useEffect is used to perform side effects in functional components.
   - Example:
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

   Explanation: In the example above, the `useEffect` hook is used to start a timer when the component mounts. The effect runs only once (due to the empty dependency array `[]`), sets up an interval to increment the seconds every second, and returns a cleanup function that clears the interval when the component unmounts.

3. **useContext**:
   - Description: useContext is used to access the value provided by the nearest Context.Provider in the component tree.
   - Example:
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

   Explanation: In the example above, the `useContext` hook is used to access the value provided by the `ThemeContext` nearest in the component tree. The `theme` value is used to set the background color of the button.

4. **useReducer**:
   - Description: useReducer is used to manage complex state logic within a component using a reducer function.
   - Example:
     ```jsx
     import React, { useReducer } from 'react';

     const initialState = { count: 0 };

     function reducer(state, action) {
       switch (action.type) {
         case 'increment':
           return { count: state.count + 1 };
         case 'decrement':
           return { count: state.count - 1 };
         default:
           return state;
       }
     }

     function Counter() {
       const [state, dispatch] = useReducer(reducer, initialState);

       return (
         <div>
           <p>Count: {state.count}</p>
           <button onClick={() => dispatch({ type: 'increment' })}>Increment</button>
           <button onClick={() => dispatch({ type: 'decrement' })}>Decrement</button>
         </div>
       );
     }
     ```

   Explanation: In the example above, the `useReducer` hook is used to manage state using the `reducer` function. The `state` represents the current state object, and `dispatch` is a function to dispatch actions. Clicking the "Increment" button dispatches an action of type 'increment', and clicking the "Decrement" button dispatches an action of type 'decrement', which updates the state accordingly.

5. **useMemo**:
   - Description: useMemo is used to memoize the result of a function, avoiding unnecessary re-computations.
   - Example:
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

   Explanation: In the example above, the `useMemo` hook is used to memoize the result of an expensive calculation. The result is calculated only when the `number` prop changes, preventing unnecessary re-computations.

6.useCallback:

Description: useCallback is used to memoize a function, preventing unnecessary re-creation of the function on every render.
Example:
jsx
Copy code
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
Explanation: In the example above, the useCallback hook is used to memoize the increment function. The increment function is only re-created when the count state changes, preventing unnecessary re-creations. This is useful when passing callbacks to child components to avoid unnecessary re-renders.

7. **useRef**:
   - Description: useRef is used to create a mutable reference that persists across renders.
   - Example:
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

   Explanation: In the example above, the `useRef` hook is used to create a reference to the input element. The `inputRef` object persists across renders, allowing us to access the DOM node and call the `focus` method to focus the input when the "Focus Input" button is clicked.

8. **useLayoutEffect**:
   - Description: useLayoutEffect is similar to useEffect, but it runs synchronously after the DOM has been updated but before the browser paints.
   - Example:
     ```jsx
     import React, { useState, useLayoutEffect } from 'react';

     function MeasureElement() {
       const [width, setWidth] = useState(0);
       const ref = useRef(null);

       useLayoutEffect(() => {
         setWidth(ref.current.offsetWidth);
       }, []);

       return <div ref={ref}>Width: {width}px</div>;
     }
     ```

   Explanation: In the example above, the `useLayoutEffect` hook is used to measure the width of an element after it has been rendered. The effect runs once (due to the empty dependency array `[]`) and sets the `width` state based on the current element's offset width.

9. **useDebugValue**:
   - Description: useDebugValue is used to display a label for custom hooks in React DevTools.
   - Example:
     ```jsx
     import { useDebugValue, useState } from 'react';

     function useCustomHook(initialValue) {
       const [value, setValue] = useState(initialValue);
       useDebugValue(value > 0 ? 'Positive' : 'Negative');

       return value;
     }
     ```

   Explanation: In the example above, the `useDebugValue` hook is used within a custom hook. When the hook is inspected in React DevTools, it will display either 'Positive' or 'Negative' based on the value. This can be helpful for providing additional debugging information for custom hooks.

