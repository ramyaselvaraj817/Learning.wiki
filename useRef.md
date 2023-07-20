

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