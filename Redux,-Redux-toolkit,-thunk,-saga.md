# REDUX

At the core of Redux is a single global state object, often referred to as the "store," that holds the entire state of your application. State changes are managed through actions, which are plain JavaScript objects that describe what happened. Reducers are functions that specify how the state changes in response to actions.

Here's a basic example of using Redux with React:

1. **Installation:**
You need to install the required packages. Run the following command in your project directory:

```bash
npm install redux react-redux
```

2. **Setting up the Store:**
Create a Redux store with a reducer that handles state changes.

```javascript
// src/redux/store.js
import { createStore } from 'redux';

const initialState = { count: 0 };

const reducer = (state = initialState, action) => {
  switch (action.type) {
    case 'INCREMENT':
      return { count: state.count + 1 };
    case 'DECREMENT':
      return { count: state.count - 1 };
    default:
      return state;
  }
};

const store = createStore(reducer);

export default store;
```

3. **Creating Actions:**
Define action creators that return action objects.

```javascript
// src/redux/actions.js
export const increment = () => ({
  type: 'INCREMENT'
});

export const decrement = () => ({
  type: 'DECREMENT'
});
```

4. **Connecting Redux to React:**
Use the `connect` function from `react-redux` to connect your React components to the Redux store.

```javascript
// src/components/Counter.js
import React from 'react';
import { connect } from 'react-redux';
import { increment, decrement } from '../redux/actions';

const Counter = ({ count, increment, decrement }) => {
  return (
    <div>
      <h2>Counter: {count}</h2>
      <button onClick={increment}>Increment</button>
      <button onClick={decrement}>Decrement</button>
    </div>
  );
};

const mapStateToProps = state => ({
  count: state.count
});

const mapDispatchToProps = {
  increment,
  decrement
};

export default connect(mapStateToProps, mapDispatchToProps)(Counter);
```

5. **Rendering in React:**
Use the `Counter` component in your app.

```javascript
// src/App.js
import React from 'react';
import Counter from './components/Counter';

function App() {
  return (
    <div className="App">
      <Counter />
    </div>
  );
}

export default App;
```

In this example, whenever the "Increment" or "Decrement" buttons are clicked, the corresponding action is dispatched, and the state is updated through the reducer. The `connect` function connects the Redux store to the `Counter` component, providing it with the `count` state and the action creators `increment` and `decrement`.

This is a simple illustration of how Redux can be used with React to manage state and actions in a predictable manner. Keep in mind that for more complex applications, you might want to organize your actions, reducers, and store into separate files and use middleware for asynchronous actions.


# REDUX TOOLKIT

Certainly! Here's how you can rewrite the same counter example using Redux Toolkit:

1. **Install Redux Toolkit:**
Make sure you have Redux Toolkit installed in your project:

```bash
npm install @reduxjs/toolkit react-redux
```

2. **Create a Slice using `createSlice`:**
In Redux Toolkit, you'll use the `createSlice` function to define a slice of your state that includes both actions and reducers. This reduces the need for separate action and reducer files.

```javascript
// src/redux/counterSlice.js
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: state => {
      state.value += 1;
    },
    decrement: state => {
      state.value -= 1;
    }
  }
});

export const { increment, decrement } = counterSlice.actions;
export default counterSlice.reducer;
```

3. **Configure Redux Store:**
Create your Redux store using the configured reducer from the `counterSlice`.

```javascript
// src/redux/store.js
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';

const store = configureStore({
  reducer: {
    counter: counterReducer
  }
});

export default store;
```

4. **Connect and Use in React Component:**
Connect your component to the Redux store and use the `useDispatch` hook to dispatch actions.

```javascript
// src/components/Counter.js
import React from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement } from '../redux/counterSlice';

const Counter = () => {
  const count = useSelector(state => state.counter.value);
  const dispatch = useDispatch();

  return (
    <div>
      <h2>Counter: {count}</h2>
      <button onClick={() => dispatch(increment())}>Increment</button>
      <button onClick={() => dispatch(decrement())}>Decrement</button>
    </div>
  );
};

export default Counter;
```

5. **Wrap with `Provider`:**
In your app's entry point, wrap your root component with the `Provider` component.

```javascript
// src/index.js
import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import store from './redux/store';
import App from './App';

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

With these changes, you've implemented the same counter example using Redux Toolkit. The use of `createSlice` combines actions and reducers, and the `configureStore` function simplifies the store setup. The rest of the code remains similar, but with reduced boilerplate and enhanced developer experience.



# REDUX 

* Redux is a library for managing global application state
* Redux is typically used with the React-Redux library for integrating Redux and React together
* Redux Toolkit is the recommended way to write Redux logic
* Redux uses a "one-way data flow" app structure
* State describes the condition of the app at a point in time, and UI renders based on that state
* When something happens in the app:
* The UI dispatches an action
* The store runs the reducers, and the state is updated based on what occurred
* The store notifies the UI that the state has changed
* The UI re-renders based on the new state
* Redux uses several types of code
* Actions are plain objects with a type field, and describe "what happened" in the app
* Reducers are functions that calculate a new state value based on previous state + an action
* A Redux store runs the root reducer whenever an action is dispatched

