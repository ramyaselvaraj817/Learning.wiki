## 1. Angular vs React

### Things to consider before starting development

1. Flexibility - how much control we have over code, how easy is it to customize
2. Development - how easy is it to setup project and start coding
3. Tools - tools available for development and debugging
4. State management
5. Performance
6. Documentation & support

### Angular?

* Angular is a full-fledged model-view-controller (MVC) framework
* provides builtin feature out of the box
* we don't have to make lot of decisions
* easy to create large applications with a lot of components.
* Framework - more structured, safer, it has opinions 
* For someone who's worked with OOP backend and things like AJAX/JQuery for frontend, Angular feels much more intuitive than React
* It has classes, interfaces, services, dependency injection, directives, modules, decorators, pipes - 
* change detection, zones, ahead-of-time compilation,Rx.js
* do no evil - won't end up bad
* developer chooses everything in react - routing, state management, translation - but it comes in the box with angular framework
* major updates every 6 months

### React

* complete control over code - both good and bad
* quick and easy
* loads faster
* flexible
* huge community and support
* stable updates

choose based on

1. Resources, talent availabilty, learning curve, community support, stability

## 2. How to optimize react application

### 1. Core Web Vitals: 
* **Largest Contentful Paint (LCP)** measures loading performance. To provide a good user experience, LCP should occur within** 2.5** seconds of when the page first starts loading. - how quickly text and images are painted in the screen
* **First Input Delay (FID)** measures interactivity. To provide a good user experience, pages should have a FID of **100 milliseconds** or less.
* **Cumulative Layout Shift (CLS)** measures visual stability. To provide a good user experience, pages should maintain a CLS of **0.1.** or less.

### Improve LCP & FID: 

Improving Largest Contentful Paint (LCP) in a React application is crucial for providing a better user experience and optimizing your website's performance. LCP measures the loading time of the largest content element on a web page, typically an image or text block. To achieve an LCP of less than 2.5 seconds, follow these optimization techniques:

1. **Optimize Images and Media**:
   - Compress and resize images to reduce their file size.
   - Use modern image formats like WebP.
   - Utilize responsive images with the `srcset` attribute.
   - Lazy load images below the fold.
   - Use the `loading="lazy"` attribute for images to enable the native lazy loading.

2. **Minimize Render-Blocking Resources**:
   - Eliminate or defer render-blocking JavaScript and CSS.
   - Load critical CSS inline to speed up the initial rendering.
   - Use code-splitting to reduce the amount of JavaScript loaded initially.

3. **Enable Browser Caching**:
   - Utilize browser caching to store assets like images, fonts, and scripts in the browser's cache, reducing the need to re-download them on subsequent visits.

4. **Reduce Server Response Time**:
   - Optimize server-side code and database queries to reduce response times.
   - Use a content delivery network (CDN) to serve content from geographically closer servers.

5. **Optimize Web Fonts**:
   - Limit the number of web fonts and weights used in your application.
   - Preload web fonts using the `link` or `font-display` CSS property.

6. **Use Efficient Components**:
   - Optimize React components for efficient rendering.
   - Use the React Profiler to identify and fix performance bottlenecks.
   - Implement shouldComponentUpdate or use PureComponent/React.memo to avoid unnecessary re-renders.

7. **Implement a Content Delivery Network (CDN)**:
    - Use a CDN to distribute assets closer to the end-users, reducing latency.

8. **Serve Resources Over HTTP/2**:
    - Ensure your server supports HTTP/2 -  primary protocol for transferring data over the web, which enables faster resource loading through multiplexing and other features.

9. **Reduce DOM Size and Complexity**:
    - Minimize the number of DOM elements and nested structures.
    - Use the `rel="noopener"` attribute for external links to avoid increased browser resource consumption.

### Improve CLS

Cumulative Layout Shift (CLS) is a web performance metric that measures visual stability on a web page. A good user experience includes minimizing unexpected layout shifts, and achieving a low CLS score is essential. To improve CLS, consider the following strategies:

1. **Reserve Space for Images and Media**:
   - For images and media elements, set explicit dimensions (width and height) in the HTML. This helps the browser allocate the appropriate space for the content, reducing layout shifts.

2. **Use the `aspect-ratio` Property**:
   - The `aspect-ratio` CSS property allows you to maintain the aspect ratio of an element, which can prevent layout shifts when the content loads.

Defining an Aspect Ratio:

You can set the aspect-ratio property on an element to define its aspect ratio. The property takes a value in the form of width/height, where both width and height are numeric values. For example, if you want a 16:9 aspect ratio, you would write:

.container {
  aspect-ratio: 16 / 9;
}

Tools used to measure performance

1. https://pagespeed.web.dev/
2. https://gtmetrix.com/
3. Lighthouse
4. Performance Insights

### 2. Calculate Import cost 
extension calculates size of your extension

### 3. Images
1. Serve appropriately sized images based on the user's device and screen size. Use the srcset, sizes attribute to provide multiple image sources with different resolutions and sizes.
2. Serve images in next-gen formats - WebP image format, which typically provides better compression and quality compared to formats like JPEG and PNG. You can use the <picture> element to provide WebP and fallback formats for compatibility.
```html

<picture>
  <source 
    type="image/webp"
    srcset="
      /image.webp?width=100 100w,
      /image.webp?width=200 200w,
      /image.webp?width=400 400w,
      /image.webp?width=800 800w
    " />
  <img ... />
</picture>
```
3. use tools like imagemin-webpack-plugin or imagemin-cli to automatically optimize images
4. Implement lazy loading for images using the `loading="lazy"` attribute for the pages which you're displaying lazily
5. use ` decoding="async" fetchPriority="high" ` for images in home screen to reduce LCP
6. Use a Content Delivery Network (CDN) to serve images (  Content is served from a server that is geographically closer to the user, improving response times. )


### 4. Code splitting with React.lazy and Suspense
```jsx

import React, { lazy, Suspense } from 'react';

const AvatarComponent = lazy(() => import('./AvatarComponent'));

const renderLoader = () => <p>Loading</p>;

const DetailsComponent = () => (
  <Suspense fallback={renderLoader()}>
    <AvatarComponent />
  </Suspense>
)

```
### 5. Intersection observer 

Intersection Observer is a JavaScript API that allows you to efficiently detect when an element, such as an image or any other DOM element, enters or exits the viewport of a web page. It's particularly useful for implementing lazy loading of images and other content, as well as for triggering animations, tracking user scroll events, and more.

```jsx
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      // Do something when the element enters the viewport
      // You can access the element via entry.target
    }
  });
});

// Target the element you want to observe
const targetElement = document.querySelector('#your-element-selector');

// Start observing the target element
observer.observe(targetElement);

```

### 6. Virtualize large lists with react-window
List virtualization, or "windowing", is the concept of only rendering what is visible to the user. 

* Measure rendering and scrolling performance. This [article](https://addyosmani.com/blog/react-window/) shows how the [FPS meter](https://developer.chrome.com/docs/devtools/evaluate-performance/#analyze_frames_per_second) in Chrome DevTools can be used to explore how efficiently items are rendered on a list.

* [React Virtualized] is a popular library that offers various components for rendering large lists, grids, and more.
* [react-window] is a modern alternative to React Virtualized, created by the same author. It's designed for rendering large lists efficiently and is more lightweight. **overscanCount **property. This allows you to define how many items outside of the visible "window" to render at all times.
* [react-infinite-scroll-component]is a simple library for adding infinite scroll to your lists.
* Intersection Observer API:You can use the [Intersection Observer API] to track when list items come into view and load more items as the user scrolls.

### 7. React - snap 
react-snap is a third-party library that pre-renders pages on your site into static HTML files. This can improve [First Paint] times in your application.

react-snap is a tool that helps with prerendering single-page applications (SPAs) built using React or other JavaScript frameworks. Prerendering is the process of generating static HTML files for each route or page of a web application, which can significantly improve the initial loading performance and search engine optimization (SEO) of the site.

react-snap is primarily used for prerendering SPAs. Prerendering means that the tool visits each route of the SPA and captures the HTML content at build time. The resulting static HTML files can be served by the web server, delivering a nearly instant initial page load experience to users.

In a normal React project, content is primarily rendered on the client side using JavaScript. The initial page load involves downloading the JavaScript bundle, executing it, and then rendering the content dynamically in the user's browser.

```jsx

"scripts": {
  //...
  "postbuild": "react-snap"
}

import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';

ReactDOM.render(<App />, document.getElementById('root'));
const rootElement = document.getElementById("root");

if (rootElement.hasChildNodes()) {
  ReactDOM.hydrate(<App />, rootElement);
} else {
  ReactDOM.render(<App />, rootElement);
}

```
If that's the case, ReactDOM.hydrate is used instead to attach event listeners to the already created HTML instead of creating it anew.

### 8.Speed up navigations in React with Quicklink

* [Prefetching] is a technique to speed up navigations by downloading the resources for the next page, ahead of time. [Quicklink]is a library that allows you to implement this technique at scale, by automatically prefetching links as they come into the view.

* In multi-page apps the library prefetches documents (e.g. /article.html), for in-viewport links, so that when the user clicks on these links they can be picked up from the [HTTP cache].

* Webpack route mainfest file- Determine chunks associated with each route

### 8. Optimize images, js, css, use cdns, 3rd party resources
### 9. Tree shaking
### 10. Service workers and caching
### 11. Optimize API request
### 12. React Profiler, Performance Insights, Lighthouse, web page tests
### 13. useMemo, useCallback, React Memo
### 14. Fragments, Web workers, 
### 15. debouncing, useTransition

### Accessibility
1. [react-axe] is a library that audits a React application and logs any accessibility issues to the Chrome DevTools console. It uses the open-source [axe](https://github.com/dequelabs/axe-core) testing library to flag any issues and their severity.

2. [eslint-plugin-jsx-a11y] is an ESLint plugin that identifies and enforces a number of accessibility rules directly in your JSX.

## 3. Tree shaking

Tree shaking is a crucial concept in modern JavaScript bundling, especially when using a tool like Webpack. It refers to the process of eliminating unused code (dead code) from your bundle to reduce its size. This not only makes your application load faster but also improves runtime performance.

 Tree shaking is a technique for optimizing the size of the JavaScript bundle by removing dead code. Dead code is any code that is included in the bundle but is never actually used or executed. Tree shaking is particularly powerful when using ES6 modules (import/export) because it allows us to identify and eliminate unused exports from our dependencies.

To utilize tree shaking effectively with Webpack, you can follow these steps:

**1. Ensure ES6 Modules:**
   - Make sure your code is written using ES6 module syntax (import/export). ES6 modules are static, which means they can be analyzed at build time to determine what is used and what is not.

**2. Use the 'production' Mode:**
   - In your Webpack configuration, set the `mode` to 'production' to enable optimizations, including minification and tree shaking.

```javascript
// webpack.config.js
module.exports = {
  mode: 'production',
  // ...other configuration options
};
```

**3. Configure Webpack:**
   - Configure Webpack to enable tree shaking by setting the `optimization` property in your `webpack.config.js`.

```javascript
// webpack.config.js
module.exports = {
  // ...other configuration options
  optimization: {
    usedExports: true,  // Enable tree shaking
  },
};
```

**4. Importing Modules:**
   - When importing modules in your code, only import what you need. This will ensure that unused exports are removed during the build.

```javascript
// Import only the parts you need
import { someFunction } from 'my-module';
```

**5. Library Target:**
   - If you're building a library that will be consumed by others, make sure your library's target is set to 'es6' in your Webpack configuration.

```javascript
// webpack.config.js
module.exports = {
  // ...other configuration options
  output: {
    libraryTarget: 'es6',
  },
};
```

By following these steps, Webpack will perform tree shaking during the build process. It will analyze your code and dependencies to determine which exports are used and which are not, resulting in a smaller, more optimized bundle. This is especially effective when you have large libraries with many exports, as unused exports are excluded from the final bundle.

In summary, tree shaking, when properly configured in Webpack, helps you eliminate dead code, reducing the size of your JavaScript bundle and improving the performance of your application."
## 4. Architecture of React / Redux

## 5. How to secure React Application

1. Use default data binding with curly braces ({}) and React will automatically escape values to protect against XSS attacks. Note that this protection only occurs when rendering textContent and not when rendering HTML attributes.
2. Avoid dynamic attribute values without custom validation. ```jsx <form action={data}>```
3. watchout for dangerous url

```jsx
function validateURL(url) {
  const parsed = new URL(url)
  return ['https:', 'http:'].includes(parsed.protocol)
}

<a href={validateURL(url) ? url : ''}>Click here!</a>

```
4. Sanitize and render HTML

```jsx

import purify from "dompurify";
<div dangerouslySetInnerHTML={{ __html:purify.sanitize(data) }} />

```
dangerouslySetInnerHTML is a property that enables developers to directly insert html content within an HTML element found in a React app.

5. Snyk VS code extension to alert you of any known vulnerabilities in your project.

6. Avoid vulnerable versions of the react and react-dom by verifying that you are on the latest version using npm outdated to see the latest versions.
7. Use the ESLint React security config to detect security issues in our code base.
8. A Content Security Policy (CSP) is a security feature that helps prevent Cross-Site Scripting (XSS) and other code injection attacks by specifying which resources are allowed to be loaded and executed by a web page. To set up a strict CSP header in your HTML, you can specify the allowed sources for various types of content, such as scripts, styles, and images. Here's an example of a strict CSP header with various rules:

```html
<meta http-equiv="Content-Security-Policy"
    default-src 'none'                  // By default, disallow all content
    script-src 'self'                   // Allow scripts from the same origin
    style-src 'self'                    // Allow styles from the same origin
    img-src 'self'                     // Allow images from the same origin
    connect-src 'self'                 // Allow XMLHttpRequest, WebSocket, and Fetch requests to the same origin
    font-src 'self'                    // Allow fonts from the same origin
    object-src 'none'                  // Disallow plugins like Flash
    frame-ancestors 'none'             // Disallow framing the page in an iframe
    upgrade-insecure-requests         // Upgrade HTTP requests to HTTPS
    block-all-mixed-content           // Block mixed content (HTTP resources on HTTPS pages)
    base-uri 'self'                   // Restrict the document's base URL
    form-action 'self'                // Define where forms can submit
    require-trusted-types-for 'script'; // Require Trusted Types for inline scripts
```


9. OWASP stands for the Open Web Application Security Project
- Broken authenticaion
- Broken access control
- XSS
- Sensitive data exposure


10. Dependency vulnerability - dependency code can contain malicious code - watch for 3rd party code updates, security fix
11. npm audit fix
12. CSP rules
13. Fortify - to audit -static code analysis
14. Authentication - accessed by right persion
15. Authorization - access based on user role / better to always be controlled by server
16. code practices

17. `rel="noopener"` is an HTML attribute used in anchor (`<a>`) tags to specify how the browser should handle the navigation of a link when it's clicked. It is primarily used to enhance security and prevent potential security vulnerabilities like cross-site scripting (XSS) attacks. Here's what `rel="noopener"` means:

- **noopener**: When a link with `rel="noopener"` is clicked, it instructs the browser to open the destination URL in a new browsing context or tab, while preventing the new tab from having access to the `window.opener` object of the originating page. 

```html
<a href="https://example.com" target="_blank" rel="noopener">Visit Example.com</a>
```

## 6. How to keep yourself updated with changing technologies

1. web.dev 

* Traversy Media: Brad Traversy covers a wide range of web development topics, including HTML, CSS, JavaScript, and various front-end frameworks.

* The Net Ninja: Offers high-quality tutorials on modern web development technologies, particularly focusing on front-end tools like Vue.js, React, and more.

* Academind: Maximilian Schwarzmüller provides in-depth tutorials on popular front-end technologies and JavaScript frameworks, such as Angular and React.

* freeCodeCamp.org: The official channel of freeCodeCamp, featuring tutorials, live coding sessions, and insights on web development and coding.

* Codevolution: Rajat S provides tutorials on front-end technologies, React, and other web development topics.

## 7. PWA
PWA - provides native app like experience

* Installable
* Offline first

TO make it PWA, 
* Adding Web manifest file - 
 The web manifest file contains metadata such as the app's name, short name, description, icons, and the start URL
 "display": "standalone" - installation prompts for the PWA
* Register service workers, deciding on what should be cached and at which point
* Served using HTTPS

Service Workers have several stages in their lifecycle, including registration, installation, activation, and fetch events. These stages are essential for creating a Progressive Web App (PWA) that can cache resources and provide offline functionality. Below, I'll provide a simple example of how to register a Service Worker, cache assets, and demonstrate the different stages in code.

**1. Registration**:

First, you need to register the Service Worker in your main JavaScript file, typically the entry point of your web application. This script registers the Service Worker with the browser. Create a file, e.g., `sw.js`, which will contain the Service Worker logic.

```javascript
// index.js (main JavaScript file)
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/sw.js')
      .then(registration => {
        console.log('Service Worker registered with scope:', registration.scope);
      })
      .catch(error => {
        console.error('Service Worker registration failed:', error);
      });
  });
}
```

**2. Service Worker File (`sw.js`)**:

In your `sw.js` file, you handle the different stages of the Service Worker lifecycle, including installation, activation, and fetching. This example demonstrates basic caching using the Cache Storage API.

```javascript
// sw.js (Service Worker)

const cacheName = 'my-cache-v1'; // Change this to invalidate the cache

self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(cacheName)
      .then(cache => {
        return cache.addAll([
          '/',
          '/index.html',
          '/styles.css',
          '/script.js',
          '/images/logo.png',
          // Add more URLs to cache as needed
        ]);
      })
  );
});

self.addEventListener('activate', event => {
  // Remove old caches if needed
});

self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request)
      .then(response => {
        // Cache hit - return the cached response
        if (response) {
          return response;
        }

        // If not found in cache, fetch from the network
        return fetch(event.request);
      })
  );
});
```

In this example:

- During the `install` event, you open a cache, `my-cache-v1`, and add URLs to cache. These are the resources that will be available offline.

- During the `activate` event, you can remove old caches if needed. For simplicity, this example does not include cache management.

- The `fetch` event intercepts network requests. If a cached response is found, it's returned. Otherwise, the request is fetched from the network. This provides offline access to cached resources.

**3. Cache Versioning**:

It's important to note that whenever you make changes to your Service Worker or the assets it caches, you should update the `cacheName` to invalidate the previous cache. This ensures that users receive the latest version of your app.

This is a basic example of caching and registering a Service Worker for a PWA. For a production-ready PWA, you'd typically use strategies like cache expiration, network-first, or cache-first, and handle more advanced scenarios. Also, ensure you include proper error handling and logic for cache management in the `activate` event.


### 8. Micro front end


### 9. JWT

JSON Web Token (JWT) is an open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm)

In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:

1. Header - The header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm being used, such as HMAC SHA256 
2. Payload - statements about an entity (typically, the user) and additional data.
3. Signature - encoded info used to verify the integrity of the JSON payload.

 This approach involves a combination of HTTP-only secure JWT tokens, access tokens, and refresh tokens to provide secure and efficient user authentication and token management. Here's the flow:

1. **User Authentication**:
   - The user initiates the authentication process by providing their credentials, typically a username and password.

2. **JWT Token Issuance**:
   - Upon successful authentication, the server generates a short-lived JWT token (access token) containing user-specific claims (e.g., user ID, role).
   - The server sets the JWT token as an HTTP-only and secure cookie and sends it in the response to the client. Marking it as 'secure' ensures it is only sent over HTTPS connections.

3. **Refresh Token Issuance**:
   - Alongside the access token, the server issues a refresh token. A refresh token is a long-lived token used for obtaining new access tokens without reauthentication.

4. **Client-Side Storage**:
   - The React application receives and securely stores the HTTP-only JWT cookie in the browser, making it inaccessible to client-side JavaScript. This provides a high level of token security.
   - The refresh token is securely stored on the client side, often in memory or a secure storage mechanism like HTTP-only cookies.

5. **Protected Requests**:
   - When the user attempts to access a protected resource, such as a specific page or API endpoint, the React application sends an HTTP request to the server.
   - The browser automatically includes the HTTP-only JWT cookie in the request headers as an access token.

6. **Access Token Validation on the Server**:
   - The server receiving the request validates the access token.
   - It checks the token's signature using the server's secret key or public key (if asymmetric encryption is used).
   - The server verifies the token's expiration date to ensure it's still valid for the requested action.

7. **Authorization Decision (Access Token)**:
   - If the access token is valid and not expired, the server grants access to the protected resource based on the user claims.
   - If the token has expired, the server responds with an authentication error.

8. **Refresh Token Usage**:
   - When the access token expires, the React application can use the refresh token to obtain a new access token.
   - A separate API endpoint or route on the server handles the refresh token request.
   - The refresh token is validated, and if it's valid, a new access token is issued. This process extends the user's session without requiring reauthentication.

9. **Stateless and Secure Authentication**:
   - This approach results in a stateless and secure authentication process.
   - There's no need to maintain session state, and the HTTP-only, secure nature of the access token protects it from client-side scripts, enhancing security.

In summary, using HTTP-only secure JWT tokens for access and refresh tokens in a React application provides a secure and efficient user authentication mechanism. The refresh token allows for seamless token renewal after the access token expires, ensuring a smooth user experience."



### Testing Library

Testing a React project is a crucial aspect of ensuring the quality and reliability of your application. When discussing testing in an interview, you can cover various aspects, including types of testing, testing frameworks, and best practices. Here's a comprehensive overview:

### **1. Types of Testing:**

### **Unit Testing:** 
This involves testing individual components, functions, or units of code in isolation. In React, this often means testing individual components to ensure they render correctly and behave as expected.

### **Integration Testing:** 
These tests focus on interactions between components and how they work together. It ensures that different parts of your application can communicate and function correctly as a whole.

### **End-to-End (E2E) Testing:** 
E2E tests simulate real user interactions with the application. Tools like Cypress and Selenium can be used to automate these tests to ensure the entire application works as expected.

### **Snapshot Testing:** 
This is a form of testing that takes snapshots of your component's rendered output and compares it to previous snapshots to detect unintended changes.

### **2. Testing Frameworks:**

###  **Jest:** 
Jest is a popular testing framework that is commonly used with React. It's developed by Facebook and includes built-in support for snapshot testing.

### **Testing Library:** 
The Testing Library family (e.g., React Testing Library, DOM Testing Library) provides a set of tools for writing tests that focus on the user's interaction with the application.

### **Enzyme:** 
Enzyme is a JavaScript testing utility for React that simplifies the testing of React components. It is often used for shallow rendering and component interaction testing.

### **3. Test Runners:**

### **Jest:** 
Jest is not just a testing framework but also a test runner. It can run tests in parallel, provide useful error messages, and has built-in support for mocking.

### **Cypress:** 
Cypress is a dedicated E2E testing tool with its test runner that runs tests in real browsers. It's known for its interactive nature, allowing you to watch tests as they run.


**Jest Syntax and Examples:**

1. **Test a Function:**
   
   ```javascript
   test('adds 1 + 2 to equal 3', () => {
       expect(add(1, 2)).toBe(3);
   });
   ```

2. **Asynchronous Testing:**

   ```javascript
   test('fetch data from API', async () => {
       const data = await fetchDataFromAPI();
       expect(data).toEqual({ name: 'John' });
   });
   ```

3. **Mock Functions:**

   ```javascript
   const mockFunction = jest.fn();
   mockFunction('arg1');
   expect(mockFunction).toHaveBeenCalledWith('arg1');
   ```

4. **Snapshot Testing:**

   ```javascript
   test('renders correctly', () => {
       const tree = renderer.create(<MyComponent />).toJSON();
       expect(tree).toMatchSnapshot();
   });
   ```

**React Testing Library Syntax and Examples:**

1. **Render a Component:**

   ```javascript
   import { render } from '@testing-library/react';
   const { getByText } = render(<MyComponent />);
   ```

2. **Find an Element by Text:**

   ```javascript
   const element = getByText('Hello, World!');
   expect(element).toBeInTheDocument();
   ```

3. **User Interaction Testing:**

   ```javascript
   fireEvent.click(buttonElement);
   expect(inputElement).toHaveValue('Clicked');
   ```

4. **Testing Forms:**

   ```javascript
   const inputElement = getByPlaceholderText('Enter your name');
   fireEvent.change(inputElement, { target: { value: 'John' } });
   expect(inputElement).toHaveValue('John');
   ```

**Cypress Syntax and Examples:**

1. **Visit a Page:**

   ```javascript
   cy.visit('/login');
   ```

2. **Interact with Elements:**

   ```javascript
   cy.get('input[name="username"]').type('john_doe');
   cy.get('input[name="password"]').type('password123');
   cy.get('button[type="submit"]').click();
   ```

3. **Assertions:**

   ```javascript
   cy.get('.message').should('contain', 'Welcome, John!');
   ```

4. **Testing Navigation:**

   ```javascript
   cy.get('a[href="/profile"]').click();
   cy.url().should('include', '/profile');
   ```

5. **Custom Commands:**

   ```javascript
   Cypress.Commands.add('login', (username, password) => {
       cy.get('input[name="username"]').type(username);
       cy.get('input[name="password"]').type(password);
       cy.get('button[type="submit"]').click();
   });

   // Usage
   cy.login('john_doe', 'password123');
   ```



Jest and React Testing Library (RTL) are both valuable tools for testing React applications, but they serve different purposes and have different testing philosophies. Let's explain and compare them, and discuss when to use one over the other, with code examples.

**Jest:**

- **Explanation**: Jest is a comprehensive JavaScript testing framework developed by Facebook. It provides a complete testing solution with a test runner, assertion library, and mocking capabilities.

- **Key Features**:
  - Built-in assertion library for making assertions about your code's behavior.
  - Mocking support for isolating components and functions during testing.
  - Snapshot testing to capture and compare the expected output of components.
  - Watch mode for automatic test re-runs during development.


**React Testing Library (RTL):**

- **Explanation**: React Testing Library is not a test runner but a set of utilities designed for testing React components with a user-centric approach. It encourages testing applications from the user's perspective and ensuring they are navigable and interactable.

- **Key Features**:
  - Focus on user interactions, finding elements by labels, text content, or attributes.
  - Encourages writing tests that closely resemble real user interactions.
  - Does not include its assertion library, allowing you to use it in combination with other testing libraries like Jest.


**When to Use One Over Another:**

1. **Use Jest**:
   - When you need a comprehensive testing solution for testing not only React components but also JavaScript code, including asynchronous code and APIs.
   - When you want to take advantage of Jest's built-in assertion library and mocking features.
   - When you need features like snapshot testing and watch mode.

2. **Use React Testing Library (RTL)**:
   - When you want to write tests that closely resemble real user interactions and follow a user-centric testing philosophy.
   - When you want to emphasize accessibility testing and ensure that your components are easily navigable and interactable using screen readers.
   - When you want a minimalistic and easy-to-learn testing library that encourages good testing practices.

3. **Using Both Together**:
   - It's common to use Jest as the test runner and assertion library while employing RTL for rendering and querying React components. This combination leverages Jest's extensive capabilities with RTL's user-centric approach.

 

### Routing

https://hygraph.com/blog/routing-in-react

### GraphQL

self service tool for API

* GraphQL is a query language for your API and a server-side runtime for executing those queries by your data. 
* GraphQL allows clients to request exactly the data they need, reducing over-fetching and under-fetching of data.
* Clients can specify the shape and structure of the response data.
* Single API endpoint for all queries.
* Write GraphQL queries using a tagged template literal (e.g., template strings with the query structure).
* Define queries to retrieve the data you need from the GraphQL server.
* Import useQuery from react-query to fetch data. Provide the query key and a function to execute the GraphQL request.
* useQuery will manage caching, data retrieval, and background data synchronization.
* Inside your React components, use the custom hooks and useQuery to fetch and manage data.

* GraphQL is a query language for APIs and a server-side runtime that provides a more efficient way for clients to request data. It differs from REST APIs in that clients can specify the exact data they need, eliminating over-fetching and under-fetching.

* For example, in REST, you might get more data than you need from fixed endpoints, but with GraphQL, you can request specific fields. This flexibility is especially beneficial for frontend development.

* React Query is a powerful library for managing and caching data in React applications. Here's how you can use it with GraphQL to fetch user data:

```jsx
import { useQuery } from 'react-query';

const GET_USER = `
  query GetUser($id: Int!) {
    user(id: $id) {
      name
      email
    }
  }
`;

function UserProfile({ userId }) {
  const { data, error, isLoading } = useQuery(['user', userId], async () => {
    const response = await fetch('/graphql', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        query: GET_USER,
        variables: { id: userId },
      }),
    });

    if (!response.ok) {
      throw new Error('Network response was not ok');
    }

    const result = await response.json();
    return result.data.user;
  });

  if (isLoading) {
    return 'Loading...';
  }

  if (error) {
    return `Error: ${error.message}`;
  }

  return (
    <div>
      <h2>{data.name}</h2>
      <p>Email: {data.email}</p>
    </div>
  );
}


```
In this example, we use useQuery to fetch user data from a GraphQL endpoint. React Query simplifies data fetching and provides caching and error handling.

## Caching in Front end

1) Caching API responses in a React project can be achieved using various techniques and libraries. Here, I'll outline two common approaches: using React Query and using browser storage mechanisms like localStorage.

### **1. Caching API Responses with React Query:**

React Query is a powerful library for data fetching, caching, and state management. It simplifies the process of caching API responses and provides efficient ways to manage your application's data.

Here's how to cache API responses using React Query:

1. Install React Query in your project:
   ```bash
   npm install react-query
   ```

2. Set up React Query by creating a `QueryClient` and providing it to your app.

3. Define a query using `useQuery` and specify the API endpoint you want to cache:

   ```javascript
   import { useQuery } from 'react-query';

   function MyComponent() {
     const { data, error } = useQuery('myData', fetchData); // 'myData' is the query key

     if (error) {
       return <div>Error: {error.message}</div>;
     }

     return (
       <div>
         {data && (
           <ul>
             {data.map((item) => (
               <li key={item.id}>{item.name}</li>
             ))}
           </ul>
         )}
       </div>
     );
   }

   async function fetchData() {
     const response = await fetch('https://api.example.com/data');
     if (!response.ok) {
       throw new Error('Network response was not ok');
     }
     return response.json();
   }
   ```

React Query will automatically cache the API response for you. It also provides features like cache invalidation and background data syncing.


### 2. HTTP Cache

HTTP caching is a crucial technique for improving web performance and reducing the load on web servers. It allows web browsers and intermediary caches to store and reuse web resources, such as web pages, images, scripts, and styles, to minimize the need for re-fetching these resources on subsequent visits. Caching operates through a set of HTTP response headers and directives, and it works by allowing the client (usually a web browser) to store copies of resources for a specified period.

**HTTP Caching Headers:**

HTTP caching is primarily controlled through HTTP response headers that the server sends to the client. These headers include:

### * **Cache-Control:** 
The `Cache-Control` header is the most crucial header for caching. It defines various directives to control how resources should be cached. Common directives include `max-age`, `no-store`, `no-cache`, `public`, `private`, and more.

### * **Expires:** 
The `Expires` header specifies an absolute date and time when a resource expires and should no longer be considered fresh.

### * **ETag:** 
The `ETag` (Entity Tag) header is a unique identifier for a specific version of a resource. It allows the server to check if the resource has changed since the last request.

### * **Last-Modified:** 
The `Last-Modified` header indicates the date and time when the resource was last modified on the server. It is used to check if the resource has changed since the last request.

**How HTTP Caching Works:**

1. **First Request:** When a user visits a web page for the first time, the browser sends a request to the server to fetch resources (e.g., HTML, CSS, JavaScript).

2. **Server Response:** The server responds with the requested resources and includes cache control headers in the response. For example:
   ```http
   Cache-Control: max-age=3600
   ```

3. **Caching:** The browser stores a copy of these resources in its cache and associates them with the URL. The resources are marked as fresh for the duration specified in the `max-age` directive (in this case, one hour).

4. **Subsequent Requests:** When the user revisits the same page or navigates to another page that requests the same resources, the browser checks its cache. If the resources are still fresh (i.e., the cache duration hasn't expired), the browser uses the cached copies instead of re-fetching them from the server.

**Code Example:**

Here's a simplified example of setting cache control headers in a Node.js server response:

```javascript
const express = require('express');
const app = express();

app.get('/index.html', (req, res) => {
  // Send a response with cache control headers
  res.setHeader('Cache-Control', 'public, max-age=3600'); // Cache for one hour
  res.sendFile('index.html', { root: __dirname });
});

app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

In this example, the server sends the `Cache-Control` header with a `max-age` directive of one hour for the `index.html` resource. Browsers will cache this resource for one hour and use the cached version for subsequent requests.

### 3. Service workers
Service workers are a critical part of Progressive Web Apps (PWAs) and can be used to cache resources in a React application, providing offline access and improved performance. A service worker is a script that runs in the background, separate from a web page, and can intercept and cache network requests. Here's an explanation and a code example of how service workers can cache resources in a React application:

**Creating a Service Worker for Caching:**

### 1. **Service Worker Registration:**

   To use a service worker in a React application, you need to register it. Typically, service worker registration is done in your main JavaScript file (e.g., `index.js`) with the `navigator.serviceWorker.register()` method.

   ```javascript
   if ('serviceWorker' in navigator) {
     navigator.serviceWorker
       .register('/service-worker.js')
       .then((registration) => {
         console.log('Service Worker registered with scope:', registration.scope);
       })
       .catch((error) => {
         console.error('Service Worker registration failed:', error);
       });
   }
   ```

   This code registers the service worker script at `service-worker.js`.

2. **Service Worker Script (`service-worker.js`):**

   Create a service worker script (e.g., `service-worker.js`) in your React application's public folder. This script can intercept network requests and cache resources.

   Here's an example of a simple service worker that caches resources on first visit and serves them from the cache on subsequent visits:

   ```javascript
   // service-worker.js

   self.addEventListener('install', (event) => {
     event.waitUntil(
       caches.open('my-cache').then((cache) => {
         return cache.addAll(['/index.html', '/static/js/main.js']);
       })
     );
   });

   self.addEventListener('fetch', (event) => {
     event.respondWith(
       caches.match(event.request).then((response) => {
         return response || fetch(event.request);
       })
     );
   });
   ```

   This code:
   - Registers a service worker and defines two event listeners.
   - In the `install` event, it caches resources when the service worker is first installed.
   - In the `fetch` event, it intercepts network requests, checks if the requested resource is in the cache, and serves it from the cache if available; otherwise, it fetches it from the network.


3. **Using Caches in React:**

In your React components, you can fetch resources like you normally would using `fetch()`. The service worker will intercept the request, and if the resource is cached, it will be served from the cache. If not, it will be fetched from the network.

4. In a service worker, you can implement various caching strategies, such as "cache-first," "network-first," or "stale-while-revalidate," to control how network requests are cached. Each strategy has its use case and helps optimize the behavior of your Progressive Web App (PWA). Here's how to implement these caching strategies in a service worker:

1. **Cache-First Strategy:**

   In a cache-first strategy, the service worker first checks the cache for the requested resource. If the resource is in the cache, it serves it from the cache. If it's not in the cache, it fetches the resource from the network, stores it in the cache for future use, and then serves it to the client.

   ```javascript
   self.addEventListener('fetch', (event) => {
     event.respondWith(
       caches.match(event.request).then((response) => {
         return response || fetch(event.request).then((networkResponse) => {
           caches.open('my-cache').then((cache) => {
             cache.put(event.request, networkResponse.clone());
           });
           return networkResponse;
         });
       })
     );
   });
   ```

2. **Network-First Strategy:**

   In a network-first strategy, the service worker first attempts to fetch the resource from the network. If the network request is successful, it serves the response to the client. If the network request fails (e.g., due to no internet connection), the service worker falls back to serving the cached resource.

   ```javascript
   self.addEventListener('fetch', (event) => {
     event.respondWith(
       fetch(event.request)
         .then((networkResponse) => {
           return networkResponse;
         })
         .catch(() => {
           return caches.match(event.request);
         })
     );
   });
   ```

3. **Stale-While-Revalidate Strategy:**

   In a stale-while-revalidate strategy, the service worker serves the cached resource to the client while simultaneously making a network request to fetch an updated version of the resource. Once the network request completes, the service worker updates the cache with the new resource.

   ```javascript
   self.addEventListener('fetch', (event) => {
     event.respondWith(
       caches.match(event.request).then((response) => {
         const fetchPromise = fetch(event.request).then((networkResponse) => {
           caches.open('my-cache').then((cache) => {
             cache.put(event.request, networkResponse.clone());
           });
           return networkResponse;
         });

         return response || fetchPromise;
       })
     );
   });
   ```

**How Network Requests Are Cached:**

In these examples, network requests are cached using the `Cache` API, which allows you to open caches, add resources to caches, and retrieve cached responses. Here's a breakdown of how network requests are cached in the service worker:

- In the `fetch` event listener, the service worker intercepts network requests.
- The service worker checks if the requested resource is already cached using `caches.match(event.request)`.
- If the resource is found in the cache, the service worker serves it directly to the client.
- If the resource is not found in the cache, the service worker makes a network request using `fetch(event.request)`.
- When the network response is received, the service worker stores the response in the cache using `caches.open('my-cache')` and `cache.put(event.request, networkResponse.clone())`.
- The service worker then serves the network response to the client.

### 4. IndexedDB 
is a low-level, NoSQL database that's built into modern web browsers. It's a powerful tool for caching data in React applications, enabling offline access and improved performance.

### 5. useMemo, React.memo, useCallback


## Jenkins

* Jenkins is an open-source automation server that is primarily used for continuous integration and continuous delivery (CI/CD) in software development. It automates the building, testing, and deployment of applications, making the development and release process more efficient and reliable.

* Version Control: We use a version control system like Git to manage our source code. Developers commit their changes to a central repository.

* Triggering Builds: Whenever a developer pushes code to the repository, Jenkins can be configured to detect these changes automatically. It can trigger a build process whenever new code is pushed to the repository.

* Build Process: Jenkins runs a predefined build process that could include tasks like compiling code, running tests, and generating build artifacts.

* Automated Testing: After the build process, Jenkins can execute automated tests on the application to ensure that it works correctly.

* Reporting: Jenkins generates reports on the build and test results, which can be sent to the development team for review.

* Deployment: Once the build and testing stages are successful, Jenkins can automatically deploy the application to a staging or production server. It can also handle deployments to multiple environments based on specific conditions

```jsx
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                // Checkout your source code from your version control system.
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                // Execute your build script (e.g., for a Node.js project).
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                // Execute your testing script (e.g., unit tests).
                sh 'npm test'
            }
        }

        stage('Deploy') {
            steps {
                // Execute your deployment script (e.g., deploy to a server or cloud platform).
                sh 'npm run deploy'
            }
        }
    }
    
    post {
        success {
            // Additional steps to run when the pipeline succeeds.
            echo 'Pipeline completed successfully!'
        }
        failure {
            // Additional steps to run when the pipeline fails.
            echo 'Pipeline failed!'
        }
    }
}




```

### Content management system - slots

