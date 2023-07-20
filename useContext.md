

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