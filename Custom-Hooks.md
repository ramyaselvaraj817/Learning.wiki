# Short Definition of Custom Hook:
A custom hook in React is a JavaScript function that follows the naming convention of starting with the prefix "use" and encapsulates reusable logic, state, or side effects, allowing it to be shared across multiple components.

# Uses of Custom Hook:
1. Reusability: Custom hooks promote code reusability by encapsulating complex logic and functionalities, reducing duplication and making it easy to share code across different components.

2. Logic Abstraction: Custom hooks abstract away complex logic, making component code cleaner, more focused on presentation, and easier to understand.

3. State Management: Custom hooks can handle stateful logic, providing a way to manage state across components without resorting to higher-order components or render props.

4. Code Organization: Custom hooks help organize code by separating concerns and making components more maintainable and readable.

5. Performance Optimization: Custom hooks, like `useMemo` and `useCallback`, can optimize performance by memoizing expensive computations or preventing unnecessary re-renders.

6. Encapsulation: Custom hooks encapsulate functionalities, providing a clean and modular way to handle specific tasks in your React application.

7. Composability: Custom hooks are composable, allowing you to combine them with other hooks or components to build more complex behaviors.

Overall, custom hooks are a powerful feature in React that contributes to cleaner, more reusable, and maintainable codebases by abstracting logic and promoting code organization. They are a key tool for developing scalable and efficient React applications.

Sample implementation of a custom hook called `useToggle`, which allows you to toggle between two states.

# useToggle

```jsx
import { useState, useCallback } from 'react';

function useToggle(initialState = false) {
  const [state, setState] = useState(initialState);

  const toggle = useCallback(() => {
    setState((prevState) => !prevState);
  }, []);

  return [state, toggle];
}
```

Usage:
```jsx
import React from 'react';
import { useToggle } from './useToggle';

function MyComponent() {
  const [isOn, toggleIsOn] = useToggle(false);

  return (
    <div>
      <p>Toggle state: {isOn ? 'ON' : 'OFF'}</p>
      <button onClick={toggleIsOn}>Toggle</button>
    </div>
  );
}
```

In this `useToggle` custom hook, we use the `useState` hook to create a state variable called `state` and a function called `setState` to update the state. The hook takes an optional `initialState` parameter, which defaults to `false`. We then use `useCallback` to memoize the `toggle` function, which toggles the state value between `true` and `false`.

The `useToggle` hook returns a tuple `[state, toggle]`, where `state` is the current state value, and `toggle` is the function to toggle the state.

Using the `useToggle` hook in a component allows you to easily manage a toggle state with minimal boilerplate code. This custom hook improves code reusability and readability by encapsulating the logic for handling toggle states into a single reusable function.



Here are several useful custom hook examples with explanations:

1. # useLocalStorage:
This custom hook allows you to persist data in local storage, retrieving and updating values across different renders.

```jsx
import { useState } from 'react';

function useLocalStorage(key, initialValue) {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error('Error retrieving data from local storage:', error);
      return initialValue;
    }
  });

  const setValue = (value) => {
    try {
      const valueToStore = value instanceof Function ? value(storedValue) : value;
      setStoredValue(valueToStore);
      localStorage.setItem(key, JSON.stringify(valueToStore));
    } catch (error) {
      console.error('Error storing data in local storage:', error);
    }
  };

  return [storedValue, setValue];
}
```

Usage:
```jsx
const [name, setName] = useLocalStorage('name', '');
```

2. # useDebounce:
This custom hook debounces a value, delaying the execution of a function until a specified amount of time has passed since the last change.

```jsx
import { useState, useEffect } from 'react';

function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}
```

Usage:
```jsx
const [searchTerm, setSearchTerm] = useState('');
const debouncedSearchTerm = useDebounce(searchTerm, 500);
```

3. # useMediaQuery:
This custom hook detects changes in a specified media query, allowing you to adapt your UI based on the screen size.

```jsx
import { useState, useEffect } from 'react';

function useMediaQuery(query) {
  const [matches, setMatches] = useState(false);

  useEffect(() => {
    const mediaQuery = window.matchMedia(query);
    setMatches(mediaQuery.matches);

    const handleMatchChange = (event) => {
      setMatches(event.matches);
    };

    mediaQuery.addEventListener('change', handleMatchChange);

    return () => {
      mediaQuery.removeEventListener('change', handleMatchChange);
    };
  }, [query]);

  return matches;
}
```

Usage:
```jsx
const isMobile = useMediaQuery('(max-width: 767px)');
```

4. # useKeyPress:
This custom hook allows you to detect when a specific key is pressed.

```jsx
import { useEffect } from 'react';

function useKeyPress(targetKey, callback) {
  useEffect(() => {
    function handleKeyPress(event) {
      if (event.key === targetKey) {
        callback();
      }
    }

    window.addEventListener('keydown', handleKeyPress);

    return () => {
      window.removeEventListener('keydown', handleKeyPress);
    };
  }, [targetKey, callback]);
}
```

Usage:
```jsx
useKeyPress('Enter', () => console.log('Enter key pressed!'));
```

5. # useClickOutside:
This custom hook detects clicks outside of a specified element.

```jsx
import { useEffect } from 'react';

function useClickOutside(ref, callback) {
  useEffect(() => {
    function handleClickOutside(event) {
      if (ref.current && !ref.current.contains(event.target)) {
        callback();
      }
    }

    document.addEventListener('mousedown', handleClickOutside);

    return () => {
      document.removeEventListener('mousedown', handleClickOutside);
    };
  }, [ref, callback]);
}
```

Usage:
```jsx
const ref = useRef();
useClickOutside(ref, () => console.log('Clicked outside!'));
```

These are just a few examples of useful custom hooks you can create to encapsulate common logic and improve the reusability and maintainability of your React components. Custom hooks are versatile, and you can create many more tailored to your specific needs and project requirements.