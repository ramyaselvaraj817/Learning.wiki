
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