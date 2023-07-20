

6. **useCallback**:

    - Description: useCallback is used to memoize a function, preventing unnecessary re-creation of the function on every render.
    - Example:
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
     Explanation: In the example above, the useCallback hook is used to memoize the increment function. The increment function is only re-created when the count state changes, preventing unnecessary re-creations. This is useful when passing callbacks to child components to avoid unnecessary re-renders.