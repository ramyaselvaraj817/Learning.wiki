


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