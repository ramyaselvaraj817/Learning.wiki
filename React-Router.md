# React Router 
React Router is a popular library for handling client-side routing in React applications. It allows you to define routes, navigate between different pages, and manage the history of your application without triggering a full page reload. React Router provides a declarative way to manage your app's UI based on the URL.

Let's explore the main concepts of React Router and see how they work with sample code:

## 1. Installation:
To use React Router in your project, you need to install it as a dependency:

```bash
npm install react-router-dom
```

## 2. Basic Setup:
Wrap your application with the `BrowserRouter` component from React Router to enable client-side routing:

```jsx
import React from 'react';
import { BrowserRouter as Router, Switch, Route, Link } from 'react-router-dom';

function App() {
  return (
    <Router>
      <nav>
        <ul>
          <li>
            <Link to="/">Home</Link>
          </li>
          <li>
            <Link to="/about">About</Link>
          </li>
          <li>
            <Link to="/contact">Contact</Link>
          </li>
        </ul>
      </nav>
      <Switch>
        <Route path="/about">
          <About />
        </Route>
        <Route path="/contact">
          <Contact />
        </Route>
        <Route path="/">
          <Home />
        </Route>
      </Switch>
    </Router>
  );
}

function Home() {
  return <h1>Home Page</h1>;
}

function About() {
  return <h1>About Page</h1>;
}

function Contact() {
  return <h1>Contact Page</h1>;
}

export default App;
```

## 3. Route Configuration:
Use the `Route` component to define routes and their corresponding components. The `Switch` component ensures that only one route is matched at a time.

## 4. Navigating between Routes:
Use the `Link` component to create links that navigate between different routes in your application.

## 5. Route Parameters:
You can use route parameters to handle dynamic segments in your URLs. For example, to handle a product ID in the URL:

```jsx
function ProductDetails() {
  const { productId } = useParams();
  return <h1>Product ID: {productId}</h1>;
}
```

## 6. Programmatic Navigation:
You can use the `useHistory` hook to perform programmatic navigation to different routes:

```jsx
import { useHistory } from 'react-router-dom';

function MyComponent() {
  const history = useHistory();

  const handleButtonClick = () => {
    history.push('/new-route');
  };

  return <button onClick={handleButtonClick}>Go to New Route</button>;
}
```

React Router provides many other features, such as nested routes, route guards, and query parameters. By mastering React Router, you can create a smooth and interactive user experience in your React applications, with seamless navigation and URL handling.