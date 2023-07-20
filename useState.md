# 1. useState:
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