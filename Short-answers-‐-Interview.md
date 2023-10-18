## REACT
1. **Fetch Data:**
   Fetching data in React typically involves making HTTP requests to a server or API to retrieve information such as JSON data. This data can be used to update the state of a React component, allowing it to render and display the information to the user.

To perform various HTTP operations (GET, POST, PUT, DELETE) in a React application, you can use the `fetch` API. Here's how you can use `fetch` for each of these operations:

### GET Request:

To perform a GET request and retrieve data from a server:

```javascript
fetch('https://example.com/api/data')
  .then(response => response.json())
  .then(data => {
    console.log(data); // Handle the retrieved data here
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

### POST Request:

To send data to a server using a POST request:

```javascript
const data = { key: 'value' };

fetch('https://example.com/api/resource', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(data),
})
  .then(response => response.json())
  .then(data => {
    console.log(data); // Handle the response from the server
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

### PUT Request:

To update data on the server using a PUT request:

```javascript
const data = { key: 'updatedValue' };

fetch('https://example.com/api/resource', {
  method: 'PUT',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(data),
})
  .then(response => response.json())
  .then(data => {
    console.log(data); // Handle the response from the server
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

### DELETE Request:

To delete data from the server using a DELETE request:

```javascript
fetch('https://example.com/api/resource', {
  method: 'DELETE',
})
  .then(response => {
    if (response.status === 204) {
      console.log('Resource deleted successfully.');
    } else {
      console.error('Error:', response.status);
    }
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

### fetch vs axios

When to Use fetch:
* Use fetch if you want a lightweight solution and prefer to work with built-in browser functionality.
* For small projects where you want to avoid external dependencies.
* When you are comfortable with handling common HTTP request and response tasks manually and don't need the conveniences provided by Axios.

When to Use Axios:
* Use Axios when you need a feature-rich and comprehensive solution for making HTTP requests.
* For larger projects and applications where you want robust error handling and global request/response interceptors.
* When you want a consistent API for handling HTTP requests across different browsers.

### Axios

```jsx
import axios from 'axios';

// Define the URL and request data (if needed)
const apiUrl = 'https://example.com/api/data';
const requestData = {
  // Request data here
};

// Making a GET request
axios.get(apiUrl)
  .then(response => {
    // Handle the response data here
    console.log(response.data);
  })
  .catch(error => {
    // Handle errors here
    console.error('Error:', error);
  });

```

### setting up interceptors
```jsx
import axios from 'axios';

// Add a request interceptor
axios.interceptors.request.use(
  config => {
    // Modify the request config (headers, etc.) before sending the request
    // For example, add an authorization token
    config.headers.Authorization = 'Bearer YourAuthToken';
    return config;
  },
  error => {
    // Handle request errors
    return Promise.reject(error);
  }
);
```
2. **Fragments:**
   Fragments in React are a way to group multiple children elements without introducing an extra DOM element. They help keep the HTML structure clean by allowing you to group elements without creating unnecessary parent containers. Fragments can be used with either the short syntax `<> ... </>` or the `<React.Fragment>` element.

3. **Class / Functional Component - Why:**
   React components can be defined as class components or functional components. Functional components are recommended because they are simpler, more concise, and easier to understand. They are also easier to test and perform better in terms of performance optimization

Functional component : 
* Simplicity and Readability
* Hooks
* Performance
* Favorable in Modern React
* Reusability
* Lightweight: Functional components are generally lightweight because they don't carry the overhead of a class instance. This means that they consume fewer resources in terms of memory and initialization time.
* No Lifecycle Methods: Functional components don't have lifecycle methods like componentDidMount, componentDidUpdate, or componentWillUnmount

4. **Pass Data from Parent to Child:**
   Data can be passed from a parent component to a child component in React by using props. Props (short for properties) are values passed from a parent component to a child component to configure and customize the child's rendering.

5. **Controlled / Uncontrolled Component:**
   Controlled components are React components whose behavior is controlled by the state. The component's value and behavior are determined by React state. Uncontrolled components, on the other hand, are typically controlled by the DOM itself. They don't rely on React state to manage their values and behavior.

```jsx
function UncontrolledComponent() {
  // Create a ref to the input element
  const inputRef = useRef(null);

  // Event handler for the form submission
  function handleSubmit(event) {
    event.preventDefault();
    alert(`Input value: ${inputRef.current.value}`);
  }

  return (
    <div>
      <h1>Uncontrolled Component Example</h1>
      <form onSubmit={handleSubmit}>
        <label>
          Enter a value:
          {/* Use the ref to access the input element */}
          <input type="text" ref={inputRef} />
        </label>
        <button type="submit">Submit</button>
      </form>
    </div>
  );
}
```
6. **Higher Order Component - Example:**
  A Higher-Order Component (HOC) is a design pattern in React used for reusing component logic. It's not a component itself but a function that takes a component and returns a new component with enhanced functionality. HOCs are a way to share behavior among multiple components without repeating the same code.

7. **Context:**
   Context is a feature in React that allows you to pass data down the component tree without having to manually pass props through each level of the tree. It's especially useful for sharing data like themes, authentication status, or language preferences.

8. **useEffect:**
   `useEffect` is a React hook used for handling side effects in functional components. It allows you to perform tasks like data fetching, DOM manipulation, or subscriptions. It runs after the component has rendered, ensuring that side effects do not block the initial rendering.

9. **Custom Hooks:**
   Custom hooks are reusable functions in React that encapsulate state logic and side effects. They allow you to separate and share behavior across multiple components. Custom hooks are created by prefixing the function name with "use."

10. **useCallback:**
    `useCallback` is a React hook used to memoize functions, which helps optimize performance by preventing unnecessary function re-creation. It's often used to optimize the rendering of child components that rely on callbacks.

11. **Lazy Loading:**
    Lazy loading is a technique in React to load components only when they are needed, which can improve the initial load time of your application. This is achieved using React's `React.lazy()` and the `Suspense` component.

12. **Routing in React:**
    Routing in React allows you to navigate between different views or pages in a single-page application (SPA). Common libraries for routing in React include React Router and Reach Router.

13. **Advantages of React:**
    - Reusable and composable components
    - Efficient virtual DOM for better performance
    - Strong community and ecosystem
    - Declarative syntax for defining UI
    - Excellent developer tools
    - Server-side rendering support
    - Easy integration with other libraries and frameworks

14. **React Hooks - List of Hooks:**
    React provides a range of hooks for managing different aspects of component behavior, such as `useState`, `useEffect`, `useContext`, `useReducer`, `useMemo`, `useRef`, `useCallback`, and more.

15. **Phases of Class Components - Lifecycle Events:**
    In class components, there are several lifecycle events, including `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount`. These events allow you to perform actions at different stages of a component's life.

16. **Optional Chaining:**
    Optional chaining is a JavaScript feature that allows you to safely access nested object properties, even if one or more of those properties are undefined or null.

17. **Optional Chaining with Double ??:**
    Optional chaining with double question marks (`??`) is an extension of optional chaining. It's used to provide a default value when a property is `null` or `undefined`. It helps prevent "cannot read property of undefined" errors.

**Optional Chaining** (?.): It allows you to safely access nested properties or methods without encountering errors if any intermediate property or method is null or `undefined.

**Nullish Coalescing Operator** (??): It provides a way to specify a default value when a variable is null or undefined.

18. **Axios vs. Fetch:**
    Axios and the `fetch` API are both used for making HTTP requests in JavaScript. Axios is a third-party library known for its ease of use and broader browser compatibility. `fetch` is a built-in API that is more low-level but native to modern browsers.

19. **GraphQL:**
    GraphQL is a query language for APIs and a runtime for executing those queries by the server. It allows clients to request only the data they need, resulting in more efficient and flexible data fetching.

20. **Material UI:**
    Material-UI is a popular open-source library for building user interfaces in a consistent and visually appealing way. It provides a set of pre-designed components following Google's Material Design guidelines.

21. **Major Features of React:**
    Major features of React include the virtual DOM, component-based architecture, declarative syntax, JSX for templating, and a rich ecosystem of libraries and tools.

22. **JSX:**
    JSX (JavaScript XML) is an extension to JavaScript that allows you to write HTML-like code within your JavaScript files. It's a

 syntax used in React for defining the structure and rendering of components.

23. **Benefits of Using Functional Components:**
    Benefits of using functional components in React include simplicity, readability, easier testing, improved performance due to React hooks, and being the preferred way to write components in modern React.

24. **State / Props:**
    In React, "state" is used for managing a component's internal data, while "props" (short for properties) are used for passing data from a parent component to a child component.

25. **Child to Parent - How to Pass Data:**
    Data can be passed from a child component to a parent component in React by using callback functions. The child component invokes a function provided by the parent to send data back.

26. **PureComponents:**
    `PureComponent` is a base class in React that automatically implements a shouldComponentUpdate method. It performs a shallow comparison of state and props to determine if a re-render is necessary, helping to optimize rendering performance.

27. **useRef, useMemo:**
    `useRef` is a React hook used for creating and accessing references to DOM elements or other values. `useMemo` is used for memoizing expensive calculations.

28. **Strict Mode in React:**
    Strict mode is an optional feature in React that helps highlight potential problems in your application. It checks for issues like unsafe lifecycle methods and legacy string ref usage.

29. **Which Lifecycle Should We Use `useState`:**
    In functional components, you can use the `useState` hook to manage component state, typically in the `render` function.

30. **CRUD Operations in React:**
    CRUD (Create, Read, Update, Delete) operations in React refer to actions performed on data or resources. They involve creating, reading, updating, and deleting data, often via HTTP requests to a server or API.

31. **Why Keys Are Used in React:**
    Keys are used in React to help the framework efficiently update and re-render lists of components. They provide a way to identify and track individual elements within a list.

32. **ClassNames for Style in React - Ways to Add Style:**
    You can apply styles to React components in various ways, such as using plain CSS, CSS-in-JS libraries, CSS modules, or third-party styling frameworks like Tailwind CSS or Material-UI.

33. **Higher Order Component & Uses:**
    A higher-order component (HOC) is a function that takes a component and returns a new component with enhanced functionality. HOCs are used for code reuse and sharing logic between components.

34. **useNavigate:**
    `useNavigate` is a function provided by the React Router library that allows you to programmatically navigate between routes in a single-page application.

35. **Limitations of React:**
    Limitations of React include a steeper learning curve for beginners, potential issues with SEO for client-rendered SPAs, and the need to choose and configure additional libraries for features like routing, state management, and form handling.

36. **Format Date in React:**
    Date formatting in React can be done using JavaScript's `Date` object or third-party libraries like Moment.js or date-fns to parse and format date strings.

37. **Optimize React App - Steps:**
    Steps to optimize a React app include using production builds, code splitting, lazy loading, optimizing assets, reducing re-renders, and following performance best practices.

38. **Rules of Hooks:**
    Rules of hooks in React include only using hooks at the top level of a component, not calling hooks inside loops or conditional statements, and following the order of hooks consistently.

39. **Prop Drilling:**
    Prop drilling is a scenario in React where props need to be passed through multiple levels of nested components, making the code less maintainable. Context or state management solutions can help address this issue.

40. **Link to Route to Another Page:**
    In React Router, you can use the `Link` component or the `useHistory` hook to navigate to another page by specifying the target route.

41. **Super Keyword in Constructor:**
    In class components, the `super` keyword is used in the constructor to call the constructor of the parent class. It is necessary when extending a class.

42. **How Multiple Stores Are Handled:**
    Multiple state management solutions, such as Redux or Mobx, can be used to handle multiple stores in a React application. Each store manages a specific section of the application's state.

43. **Params Passed in Redux Store:**
    Parameters can be passed in the Redux store by dispatching actions that include payload data, which can be used to update the state managed by Redux reducers.

44. **How Different Timezones Are Handled in React:**
    Handling different time zones in React can be done by converting and formatting dates using libraries like Moment.js or date-fns, or by using the browser's `Intl.DateTimeFormat` for localized time display.

45. **Can We Have Multiple Render Methods in React:**
    In class components, there is typically only one `render` method. However, you can conditionally render different content within that method based on logic or state.

46. **Window History in Routing:**
    Window history, accessible via the `window.history` object, allows you to manipulate the browser's session history. In React routing, it's often used with the HTML5 History API to navigate between pages without full page reloads.

47. **Security in React:**
    Security considerations in React include protecting against cross-site scripting (XSS) attacks by sanitizing user input and using JSX to render content safely. Additionally, securing API requests and implementing proper access control are important.

48. **Optimization in React / How to Improve Performance:**
    Performance optimization in React involves techniques like code splitting, lazy loading, minimizing re-renders, using memoization, optimizing assets, and profiling with tools like the React DevTools.

49. **How to Prevent Re-renders in React:**
    To prevent unnecessary re-renders in React, use techniques like shouldComponentUpdate (for class components), `React.memo`, `useMemo`, and `useCallback`. Also, consider optimizing the component's rendering logic.

50. **Routes**

<BrowserRouter> and <HashRouter>: These components provide the routing context for your application. <BrowserRouter> uses the HTML5 History API, while <HashRouter> uses the URL hash to manage routing.

<Route>: This component is used to define individual routes. It specifies which component should be rendered for a particular path.

<Link>: The <Link> component is used for navigation. It creates anchor-like links that enable users to navigate to different routes.

<Switch>: The <Switch> component is used to render the first matching <Route>. It helps avoid rendering multiple components for a single URL.

Route parameters are dynamic parts of a URL that are specified using a colon (:) followed by a parameter name. For example, /:id represents a route parameter named id. You can access route parameters in your components through the match prop, like match.params.id.

You can handle 404 routes by creating a <Route> with a path of "*" (a wildcard). This route is matched when no other routes match the current URL, allowing you to render a "Not Found" component.

## REDUX

### 1. **What is Redux?**
   
   Redux is an open-source JavaScript library commonly used in React applications. It serves as a state management tool that helps manage the application's state in a predictable and centralized manner. Redux implements the Flux architecture and provides a unidirectional data flow, making it easier to understand and maintain the state of an application, especially in large and complex projects.

### 2. **Main Three Components of Redux:**
   
   Redux is composed of three main components:

   - **Actions:** Actions are plain JavaScript objects that represent events or changes in the application's state. They include a type and payload, which describes what should be done. Actions are dispatched to request state changes.

   - **Reducers:** Reducers are pure functions responsible for handling actions and determining how the application's state should change in response to those actions. They take the current state and an action as input and return a new state.

   - **Store:** The store is a single, centralized object that holds the entire state of the application. It is where the application's state data is stored and made available to components. The store is created using the `createStore` function provided by Redux.

### 3. **Action, Reducer, Store, Dispatch, useSelector:**

   - **Action:** An action is a plain JavaScript object that describes a change in the application's state. It has a `type` property, which is a string that indicates the type of action, and an optional `payload` property, which carries data associated with the action.

   - **Reducer:** A reducer is a pure function that specifies how the application's state should change in response to actions. Reducers take the current state and an action as input and return a new state.

   - **Store:** The store is a container that holds the application's state data. It provides methods for retrieving the current state, dispatching actions to change the state, and subscribing to state changes.

   - **Dispatch:** Dispatch is a method provided by the store that allows you to send an action to the store, triggering a state change.

   - **useSelector:** In a React-Redux application, the `useSelector` hook is used to access the state stored in the Redux store. It allows functional components to select and extract specific pieces of the state they need.

### 4. **When to Use Redux:**

   Redux is suitable in the following scenarios:

   - **Large-Scale Applications:** Redux is most beneficial in large and complex applications where state management becomes challenging. It provides a clear and organized way to manage the application's state.

   - **Shared State:** When multiple components need access to the same state, Redux can provide a centralized and consistent approach to managing that shared state.

   - **Predictable State Changes:** If you require a clear and predictable pattern for handling state changes and actions in your application, Redux enforces a strict, unidirectional data flow, making it easier to reason about changes in your application.

   - **Time Travel Debugging:** Redux offers time-travel debugging, allowing you to record and replay state changes. This is invaluable for debugging and understanding how your application's state evolves over time.

   - **Server-Side Rendering (SSR):** Redux integrates well with server-side rendering (SSR), making it a good choice for applications that need server-side rendering for improved SEO and performance.

   However, for smaller applications or those with simpler state management needs, using the built-in React `useState` and `useReducer` hooks might be a more lightweight and appropriate choice.


## NEXTJS
1. **What is Next.js, and Why Choose It Over Gatsby:**
   Next.js is a popular React framework for building web applications. It offers features like server-side rendering, static site generation, and routing, making it a powerful choice for building dynamic and high-performance applications. You might choose Next.js over Gatsby for more complex applications that require server-side rendering (SSR) or when you prefer more flexibility in terms of data fetching and server-side logic.

2. **How Server-Side Rendering Works and Its Benefits:**
   Server-side rendering (SSR) involves rendering web pages on the server and sending fully-rendered HTML to the client. The benefits of SSR include:
   - Improved SEO because search engines can easily crawl and index the content.
   - Faster initial page load times as the server sends pre-rendered content.
   - Better user experience as users see content more quickly.
   - Effective handling of data that depends on server-side information.
   - Improved security by not exposing sensitive data in client-side code.

3. **Global State in Next.js:**
   Next.js doesn't provide a built-in global state management solution, but you can implement global state using various libraries like Redux, Mobx, or React Context API. The choice of a global state management solution depends on your project's requirements and complexity.

4. **How to Optimize a Next.js App:**
   To optimize a Next.js app, consider the following:
   - Code splitting to load only necessary code for each route.
   - Memoization with `useMemo` and `useCallback` to avoid unnecessary re-renders.
   - Caching data and using CDN for assets to reduce server load.
   - Minimizing requests and optimizing assets for performance.
   - Profiling and monitoring the app using tools like Next.js telemetry and React DevTools.

5. **What Are Server Components:**
   Server Components are an experimental feature in Next.js that aims to bring server-side rendering to the component level. They allow parts of a page to be rendered and executed on the server while other parts can remain on the client, providing a balance between client-side and server-side rendering. Server Components can help optimize performance and allow for dynamic loading of server-rendered parts of the page. .

## SERVER SIDE RENDERING
## SEO

## HTML
1. **HTML5 / HTML:**
   HTML5 is the latest version of the Hypertext Markup Language used to structure content on the web. It introduced new features, elements, and APIs for building modern web applications. HTML (Hypertext Markup Language) is the standard markup language for creating web pages and web applications.
n HTML5, if you don't provide a <!DOCTYPE> declaration at the beginning of your HTML document, modern browsers will still render the page, but they will use what is known as "quirks mode." Quirks mode is a rendering mode that emulates the rendering behavior of older, non-standard HTML specifications for compatibility with legacy content.

2. **Upload Files in HTML - Tags Used:**
   To upload files in HTML, you can use the `<input>` element with the `type` attribute set to "file." This allows users to select and upload files from their local device.

   Example:
   ```html
   <input type="file" id="fileInput" name="file" accept=".jpg, .png">
   ```

3. **Lazy Loading in HTML:**
   Lazy loading is not a feature provided by HTML itself. However, it can be implemented using JavaScript to load resources (such as images) on-demand to improve page load performance.

4. **What is `<!DOCTYPE html>`:**
   `<!DOCTYPE html>` is a document type declaration (DTD) in HTML5 that specifies the document type and version. It tells the browser that the document is an HTML5 document and helps the browser render the content correctly.

5. **Inline Block, Block, Inline Elements:**
   - **Inline Elements:** These elements do not start on a new line and only take up as much width as necessary. Examples include `<span>`, `<a>`, and `<em>`.
   - **Block Elements:** These elements start on a new line and take up the full width of their parent container. Examples include `<div>`, `<p>`, and `<h1>`.
   - **Inline-Block Elements:** These elements behave like inline elements but can have a width and height specified like block elements. Examples include `<img>` and `<button>`.

6. **Purpose of Using Meta Tags:**
   Meta tags are used to provide metadata about the HTML document, such as character encoding, viewport settings, author information, and descriptions for search engines. They help browsers and search engines interpret and display web pages correctly.

7. **HTML5 New Tags:**
   HTML5 introduced several new structural and semantic elements like `<header>`, `<nav>`, `<section>`, `<article>`, `<aside>`, `<footer>`, and more to improve the markup and provide better context for web content.

8. **What is `<iframe>`, How is it Used:**
   `<iframe>` is an HTML element used to embed another HTML document or web page within the current page. It's commonly used for including external content like maps, videos, and other web applications in an HTML document.

9. **Engines in Browsers:**
   Different web browsers use different JavaScript engines to execute JavaScript code. Examples include:
   - Chrome: V8
   - Firefox: SpiderMonkey
   - Internet Explorer: Chakra (deprecated in favor of Microsoft Edge's ChakraCore)

10. **Character Encoding in HTML:**
    Character encoding in HTML specifies how characters are represented and stored in a web page. Common character encodings include UTF-8, UTF-16, ISO-8859-1, and more. UTF-8 is the most widely used encoding for web content.

11. **IndexedDB in HTML:**
    IndexedDB is a low-level JavaScript API for storing and retrieving structured data on the client-side, providing a more powerful and flexible way to work with client-side databases compared to web storage options like local storage or session storage.

12. **`data-*` Attributes in HTML:**
    `data-*` attributes are custom attributes in HTML that allow you to store extra data associated with an HTML element. They are often used in JavaScript to attach data to elements for scripting purposes.

13. **Add Video in HTML:**
    You can add video to an HTML page using the `<video>` element, specifying the video file's source URL and providing controls for users to play, pause, and adjust settings.

   Example:
   ```html
   <video controls>
     <source src="video.mp4" type="video/mp4">
     Your browser does not support the video tag.
   </video>
   ```

14. **Display None vs. Visibility Hidden:**
    - `display: none;` removes an element from the layout, making it invisible and not taking up any space.
    - `visibility: hidden;` hides an element but still occupies space in the layout.

15. **Types of Web Storage in HTML5:**
    HTML5 provides two types of web storage:
    - **Local Storage:** Stores data with no expiration date.
    - **Session Storage:** Stores data only for the duration of a page session.

16. **Formatting Tags:**
    Formatting tags in HTML include `<strong>`, `<em>`, `<u>`, `<del>`, `<sub>`, `<sup>`, and more. They are used to apply various formatting styles to text.

17. **Layout Elements:**
    Layout elements include `<div>`, `<section>`, `<main>`, and other elements used for structuring and formatting content on web pages.

18. **Difference Between Border and Outline:**
    - **Border:** The border is part of the element's box model and affects the size and layout of the element. It can have properties like color, style, and width.
    - **Outline:** The outline is drawn outside the border and doesn't affect the element's layout. It's often used for highlighting elements on user interaction.

19. **srcset and sizes:**
```html
<img src="small.jpg"
     srcset="large.jpg 1024w,
             medium.jpg 640w,
             small.jpg 320w"
     sizes="(min-width: 480px) 50vw,
            (min-width: 1024px) 33.3vw,
            100vw"
     alt="A forest" />

```

srcSet is a comma separated list of images. The first part consisting of the file path and name (like src) followed by a space and a width descriptor which is simply the actual width of your image followed by 'w'.

sizes is a comma separated list of media queries. The first part consists of the media query followed by a space and then a length. Here I chose to use 'vw' describing the width of the image relative to the viewport (viewport width).
## CSS

1. **Frameworks in CSS:**
   CSS frameworks, also known as CSS libraries or CSS toolkits, are pre-written, standardized CSS codebases that provide a set of styles, components, and layout systems to speed up web development. Popular CSS frameworks include Bootstrap, Foundation, and Bulma.

2. **Visibility Hidden vs. Display None:**
   - `visibility: hidden;` hides an element while it still occupies space in the layout.
   - `display: none;` hides an element and removes it from the layout, so it doesn't occupy any space.

3. **Margin vs. Padding:**
   - **Margin:** Margin is the space outside an element's border. It separates the element from other elements.
   - **Padding:** Padding is the space inside an element's border. It separates the element's content from its border.

4. **3 Ways of Using CSS in HTML:**
   - Inline CSS: CSS styles are applied directly to individual HTML elements using the `style` attribute.
   - Internal (Embedded) CSS: CSS styles are placed within a `<style>` element in the HTML document's `<head>` section.
   - External CSS: CSS styles are placed in an external CSS file and linked to the HTML document using the `<link>` element.

5. **Position Attributes:**
   CSS provides several positioning attributes:
   - `static`: The default positioning; elements are positioned in the order they appear in the HTML document. ( normal document flow )
   - `relative`: Elements are positioned relative to their normal position.
   - `absolute`: Elements are positioned relative to their nearest positioned ancestor.
   - `fixed`: Elements are positioned relative to the viewport and stay fixed in place when scrolling.
   - `sticky`: Elements are positioned based on the user's scroll position and behave like `relative` until a certain scroll threshold is reached. ( hybrid between absolute and relative )

Positioning context - Viewport, body, html, <..any element ../>
1. When we set an element position absolute - it's position is removed from the normal document flow, position relative to containing element.
2.  Fixed is always position relative to viewport

6. **Center Element with Flex (With/Without):**
   To center an element using Flexbox:
   - With Flex: Set `display: flex;` on the parent container and use `justify-content: center;` and `align-items: center;` to center the child element.
   - Without Flex: Use `text-align: center;` on the parent for horizontally centering, and set `line-height` and `height` for vertically centering inline or inline-block elements.

```jsx
.centered {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }
```
7. **Common Use Cases of Pseudo-Element and Pseudo-Class:**
   - Pseudo-Element (e.g., `::before`, `::after`): Used for adding content before or after an element, often for decorative or structural purposes.
   - Pseudo-Class (e.g., `:hover`, `:active`, `:focus`): Used to define the special state or behavior of an element. For example, `:hover` styles are applied when the mouse hovers over an element.

8. **Box Model:**
   The box model is a core concept in CSS that defines how elements are rendered as boxes. It includes content, padding, border, and margin. The width of an element is calculated as the sum of these parts.

9. **Z-Index and Uses:**
   `z-index` is a CSS property that controls the stacking order of positioned elements. It's used to determine which elements appear on top when they overlap. Elements with higher `z-index` values appear above elements with lower values.

10. **Specificity in CSS:**
    Specificity determines which CSS rule takes precedence when multiple conflicting rules target the same element. It is calculated based on selectors' weight and the number of IDs, classes, and elements.

11. **Descendant, Child, Sibling, Adjacent Sibling Selectors:**
    - Descendant Selector (space): Selects elements that are descendants of a specified element.
    - Child Selector (>): Selects elements that are a direct child of a specified element.
    - Sibling Selector (~): Selects elements that are siblings (share the same parent) and appear later in the document.
    - Adjacent Sibling Selector (+): Selects elements that are immediate siblings and appear immediately after the specified element.

12. **Difference Between Absolute and Fixed Positioning:**
    - `position: absolute;`: Positioned relative to its nearest positioned ancestor. It scrolls with the page.
    - `position: fixed;`: Positioned relative to the viewport and remains fixed, even when the page is scrolled.

13. **How to Make a Page Responsive:**
    To make a web page responsive, use techniques like fluid grids, media queries, and flexible layout units (e.g., percentages). Adjust font sizes and images for various screen sizes, and consider mobile-first design.

14. **Media Query:**
    Media queries in CSS allow you to apply styles based on device characteristics, such as screen width, height, orientation, and pixel density. They are commonly used for responsive design.

15. **CSS Selectors:**
    CSS selectors are patterns used to select and style HTML elements. Examples include element selectors (e.g., `p`), class

16. ** CSS Grid vs Flexbox **

17. transform - translate 

The transform: translate() CSS property is used to move or translate an element along the X and Y axes within its own containing block, without affecting the layout of other elements on the page. It's a powerful tool for various positioning and animation effects. The translate() function takes one or two parameters to specify the translation along the X and Y axes.

Here's how it works:

One Parameter (X-axis translation):

transform: translate(x); moves the element horizontally along the X-axis.
x can be a positive or negative value, specifying the number of CSS pixels by which the element is moved to the right (positive) or left (negative).
For example, transform: translate(50px); moves the element 50 pixels to the right, and transform: translate(-20px); moves it 20 pixels to the left.
Two Parameters (X and Y-axis translation):

transform: translate(x, y); moves the element both horizontally (X-axis) and vertically (Y-axis).
x specifies the horizontal translation (positive to the right, negative to the left).
y specifies the vertical translation (positive downward, negative upward).
For example, transform: translate(50px, 20px); moves the element 50 pixels to the right and 20 pixels downward, creating a diagonal effect.

CSS Grid - Two dimensional positioning
Flexbox - One dimesnional positioning

## SASS/SCSS
### 1. what is sass/ uses of sass
### 2. 

## JAVASCRIPT

### 1. Array Methods, difference between map, filter, forEach, filter, find, some, every, forEach
### 2. Callback function
### 3. Async function / await
### 4. Spread, rest, destructure, default - example 
### 5. Object oriented programming concepts
### 6. class, objects , ways to create object
### 7. polymorphism
### 8. == & ===
### 9. setTimeout, setInterval
### 10. var, let, const
### 11. promise
### 12. datatypes in JS
### 13. hoisting in JS
### 14. closure
### 15. shallow copy & deep copy
### 16. call,apply,bind
### 17. async defer
### 18. what is anonymous function
### 19. generators, use
### 20. JS array method to add to 2nd and 4th element
### 21. XHR
### 22. where you can find session details in dev tools
### 23. web storage used
### 24. currying
### 25. prototypal inheritance
### 26. ways to merge array in javascript
### 27. typeof null - object
### 28. ways to shallow clone an object
### 29. why null == undefined is true
### 30 differences between arrow and regular functions
### 31. this in javascript1. **Array Methods - Difference Between `map`, `filter`, `forEach`, `find`, `some`, `every`:**

   - `map`: Creates a new array by applying a function to each element in the original array.
   - `filter`: Creates a new array with elements that pass a test defined by a function.
   - `forEach`: Executes a provided function once for each array element.
   - `find`: Returns the first array element that satisfies a provided testing function.
   - `some`: Checks if at least one element in the array satisfies a given condition.
   - `every`: Checks if all elements in the array satisfy a given condition.

   Example:
   ```javascript
   const numbers = [1, 2, 3, 4, 5];

   const doubled = numbers.map(num => num * 2); // [2, 4, 6, 8, 10]
   const evenNumbers = numbers.filter(num => num % 2 === 0); // [2, 4]
   numbers.forEach(num => console.log(num)); // Logs each number
   const firstEven = numbers.find(num => num % 2 === 0); // 2
   const hasOdd = numbers.some(num => num % 2 !== 0); // true
   const allEven = numbers.every(num => num % 2 === 0); // false
   ```

2. **Callback Function:**
   A callback function is a function passed as an argument to another function and is executed after the completion of that function. It is commonly used for asynchronous operations or to allow behavior to be defined by the caller.

   Example:
   ```javascript
   function fetchData(url, callback) {
     // Simulate an asynchronous operation
     setTimeout(() => {
       const data = "Data fetched successfully";
       callback(data);
     }, 1000);
   }

   function processFetchedData(data) {
     console.log(data);
   }

   fetchData("https://example.com/data", processFetchedData);
   ```

3. **Async Function / Await:**
   Async functions in JavaScript allow you to write asynchronous code using a synchronous-like syntax. `await` is used within an async function to wait for a promise to resolve before proceeding.

   Example:
   ```javascript
   async function fetchData() {
     try {
       const response = await fetch("https://example.com/api/data");
       const data = await response.json();
       console.log(data);
     } catch (error) {
       console.error(error);
     }
   }

   fetchData();
   ```

4. **Spread, Rest, Destructure, Default - Examples:**

   - Spread (Array):
     ```javascript
     const arr1 = [1, 2, 3];
     const arr2 = [...arr1, 4, 5]; // Creates a new array [1, 2, 3, 4, 5]
     ```

   - Rest (Function Parameters):
     ```javascript
     function sum(...numbers) {
       return numbers.reduce((total, num) => total + num, 0);
     }
     console.log(sum(1, 2, 3, 4)); // 10
     ```

   - Destructuring:
     ```javascript
     const person = { name: "Alice", age: 30 };
     const { name, age } = person; // Destructures object properties
     console.log(name, age); // "Alice" 30
     ```

   - Default:
     ```javascript
     function greet(name = "Guest") {
       console.log(`Hello, ${name}!`);
     }
     greet(); // "Hello, Guest!"
     greet("Alice"); // "Hello, Alice!"
     ```

5. **Object-Oriented Programming Concepts:**
   Object-oriented programming (OOP) concepts include:
   - Encapsulation
   - Inheritance
   - Polymorphism
   - Abstraction

### Encapsulation:

Encapsulation is the concept of bundling data (attributes or properties) and the methods (functions) that operate on that data into a single unit known as a class. The class serves as a blueprint for creating objects. It allows you to hide the internal details of how an object works, exposing only the necessary functionality through well-defined interfaces. Encapsulation helps in achieving data protection and preventing unauthorized access or modification of an object's internal state.

### Inheritance:

Inheritance is a mechanism in OOP that allows one class (the child or subclass) to inherit properties and behaviors from another class (the parent or superclass). Inheritance promotes code reuse and allows you to create new classes that are based on existing classes. The child class can extend or override the attributes and methods of the parent class, enabling a hierarchy of classes with varying levels of specialization.

### Polymorphism:

Polymorphism is the ability of different objects to respond to the same method or message in their own specialized way. It allows you to write code that can work with objects of multiple classes and handle them uniformly. Polymorphism is often achieved through method overriding, where a subclass provides its implementation of a method defined in a parent class. This concept is essential for achieving flexibility and extensibility in software design.

### Abstraction:

Abstraction is the process of simplifying complex reality by modeling classes based on the essential properties and behaviors of real-world entities. It involves focusing on what an object does (its methods) rather than how it does it (the implementation details). Abstraction allows you to create a high-level view of an object while hiding the low-level complexities. It's a key concept in OOP that helps in managing complexity and making code more understandable and maintainable.

6. **Class, Objects, Ways to Create Objects:**
   - Class: A blueprint for creating objects with shared properties and methods.
     ```javascript
     class Person {
       constructor(name) {
         this.name = name;
       }
     }
     const person = new Person("Alice");
     ```

   - Object Literal:
     ```javascript
     const person = { name: "Alice" };
     ```

   - Object Constructor:
     ```javascript
     function Person(name) {
       this.name = name;
     }
     const person = new Person("Alice");
     ```

7. **Polymorphism:**
   Polymorphism is the ability of different objects to respond to the same method or function in a way that is appropriate for their individual types. It allows for code reusability and flexibility in handling various object types.

8. **== vs ===:**
   - `==` (Equality Operator): Compares values after type coercion. It may not consider types.
   - `===` (Strict Equality Operator): Compares values without type coercion. It checks both values and types.

9. **setTimeout, setInterval:**
   - `setTimeout`: Executes a function or code after a specified time delay (in milliseconds).
     ```javascript
     setTimeout(() => console.log("Delayed"), 1000);
     ```

   - `setInterval`: Repeatedly executes a function or code at a specified interval (in milliseconds).
     ```javascript
     setInterval(() => console.log("Repeated"), 1000);
     ```

10. **var, let, const:**
    - `var`: Function-scoped variable declaration (pre-ES6).
    - `let`: Block-scoped variable declaration.
    - `const`: Block-scoped constant variable declaration.

11. **Promise:**
    A `Promise` is an object representing the eventual completion or failure of an asynchronous operation. It allows handling asynchronous operations in a more structured and readable way.

12. **Data Types in JS:**
    Common data types in JavaScript include Number, String, Boolean, Object, Array, Function, Null, and Undefined.

13. **Hoisting in JS:**
    Hoisting is a JavaScript behavior where variable and function declarations are moved to the top of their containing scope during compilation. Variable declarations are hoisted, but not their initializations.

14. **Closure:**
    A closure is a function that retains access to its outer (enclosing) function's scope, even after the outer function has finished executing. Closures are often used for data encapsulation and creating private variables.

15. **Shallow Copy & Deep Copy:**
    - Shallow Copy: Creating a new object or array with the same top-level properties or elements as the original. Nested objects or arrays are still references.
    - Deep Copy: Creating a new object or array with completely cloned properties or elements, including nested objects or arrays.

16. **Call, Apply, Bind:**
    - `call`: Invokes a function with a specified `this` value and individual arguments.
    - `apply`: Invokes a function with a specified `this` value and an array of arguments.
    - `bind`: Returns a new function with a specified `this` value, but doesn't execute it immediately.

17. **Async, Defer:**
    - `async`: Loads the script asynchronously and doesn't block rendering while the script is being fetched.
    - `defer`: Loads

 the script asynchronously but ensures it's executed in order, right before the DOM is fully parsed.

18. **Anonymous Function:**
    An anonymous function is a function without a named identifier. They are often used as arguments to other functions or for one-time use.

19. **Generators:**
    Generators are special functions in JavaScript that can be paused and resumed. They use the `function*` syntax and the `yield` keyword to control the flow of execution.

20. **JS Array Method to Add to 2nd and 4th Element:**
    You can use the `splice` method to add elements at specific positions in an array.
    ```javascript
    const array = [1, 2, 3, 4, 5];
    array.splice(1, 0, 10); // Adds 10 at the 2nd position
    array.splice(3, 0, 20); // Adds 20 at the 4th position
    ```

21. **XHR (XMLHttpRequest):**
    XMLHttpRequest is an API used to make HTTP requests from the browser, allowing you to retrieve data from a URL without having to refresh the whole page.

22. **Session Details in Dev Tools:**
    You can find session details in the "Application" tab of the browser's developer tools, under the "Cookies" or "Session Storage" section.

23. **Web Storage:**
    Web storage includes `localStorage` and `sessionStorage`, which allow you to store key-value pairs on the client side. `localStorage` persists data across sessions, while `sessionStorage` stores data for the duration of a page session.

24. **Currying:**
    Currying is a technique in which a function with multiple arguments is transformed into a sequence of unary functions. It helps with partial function application and functional composition.

25. **Prototypal Inheritance:**
    JavaScript uses prototypal inheritance, where objects can inherit properties and methods from other objects through their prototype chain.

26. **Ways to Merge Arrays in JavaScript:**
    - `concat`: Combines arrays and returns a new array.
    - `spread operator (...)`: Merges arrays into a new array using the spread syntax.
    - `push` with `apply` or `push` with the spread operator for in-place merging.

27. **typeof null - "object"**
    In JavaScript, `typeof null` returns "object," which is considered a historical mistake in the language.

28. **Ways to Shallow Clone an Object:**
    - `Object.assign({}, obj)`: Clones an object without deep copying.
    - Spread operator for shallow copying: `{ ...obj }`.

29. **Why `null == undefined` is True:**
    In JavaScript, `null` and `undefined` are loosely equal (but not strictly equal) because they are often used interchangeably in various contexts.

30. **Differences Between Arrow and Regular Functions:**
    - Arrow functions do not have their own `this` and use the `this` value of their enclosing lexical context.
    - Arrow functions cannot be used as constructors.
    - Arrow functions have a more concise syntax.

31. **`this` in JavaScript:**
    The value of `this` depends on how a function is called:
    - In a regular function, `this` refers to the object that called the function.
    - In an arrow function, `this` refers to the enclosing lexical context.

   Example:
   ```javascript
   const obj = {
     name: "Alice",
     greet: function() {
       console.log(`Hello, ${this.name}`);
     }
   };
   obj.greet(); // "Hello, Alice"
   ```


## TYPESCRIPT
### 1. what is typescript, why it is used
### 2. 

## PWA
### 1. what is PWA, how to implement

## ACCESSIBILITY
## DEPLOYMENT
## TESTING

1. **What is Jest:**
   Jest is a popular JavaScript testing framework that is commonly used for testing JavaScript code, including React applications. It is known for its simplicity and ease of use. Jest includes features like test runners, assertions, mocking, and test utilities, making it suitable for unit testing and snapshot testing.

   Example of a simple Jest test:
   ```javascript
   test("adds 1 + 2 to equal 3", () => {
     expect(1 + 2).toBe(3);
   });
   ```

2. **What is Jasmine:**
   Jasmine is another popular JavaScript testing framework. It is often used for behavior-driven development (BDD) testing. Jasmine provides a clean and expressive syntax for writing tests, and it includes features like test suites, spies, and custom matchers.

   Example of a simple Jasmine test:
   ```javascript
   describe("A suite", function() {
     it("contains a spec with an expectation", function() {
       expect(true).toBe(true);
     });
   });
   ```

3. **What is RTL (React Testing Library):**
   React Testing Library (RTL) is a set of utilities for testing React components. It emphasizes testing components in a way that is more similar to how they are used by end-users. RTL provides functions for querying and interacting with components based on their rendered output.

   Example of using RTL to test a React component:
   ```javascript
   import { render, screen } from '@testing-library/react';
   import MyComponent from './MyComponent';

   test('renders MyComponent', () => {
     render(<MyComponent />);
     const element = screen.getByText('Hello, World!');
     expect(element).toBeInTheDocument();
   });
   ```

4. **Cypress:**
   Cypress is an end-to-end testing framework for web applications. It is designed for writing integration and acceptance tests that simulate user interactions. Cypress provides a real-time preview of your application as the tests run and offers a comprehensive set of commands for testing.

   Example of using Cypress to test a web application:
   ```javascript
   it('Visits the homepage and clicks a button', () => {
     cy.visit('/');
     cy.contains('Click Me').click();
   });
   ```

5. **Integration Testing:**
   Integration testing is a type of software testing where individual components or modules of an application are tested as a group to ensure they work together correctly. It focuses on identifying issues that arise when different parts of the application interact.

6. **How do you get an element by class name:**
   In JavaScript, you can get an element by its class name using the `document.getElementsByClassName` method. It returns a collection of elements with the specified class name.

   Example:
   ```javascript
   // Get all elements with the class name "my-class"
   const elements = document.getElementsByClassName('my-class');

   // To access a specific element by index
   const firstElement = elements[0];
   ```

   In React, you can use the `className` prop to apply a class to an element and use CSS selectors or libraries like `querySelector` or `getElementsByClassName` to select elements by class name for testing or manipulation.

## NPM/YARN
## SECURITY/ AUTHENTICATION / AUTHORIZATION 
