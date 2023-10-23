## 1. Work Experience

### OPTUM INSIGHTS: Healthcare and Technology space

1. user-friendly UI ( MediConnect ) for browsing and displaying medical documents stored within Optum Insight's storage service
2. providing auditors access to medical records that are relevant to insurance claims.
3. Document Management System, implemented a feature for users to view, upload, and delete documents with permission-based access and authorization.

### OPTUM

Optum serves customers through three businesses: Optum Health, Optum Insight and Optum Rx.
Manager: Dan Bulzarik, team: Geo Min, Jay Park
Location : Eden Prairie

### Components 

Creating a user-friendly UI for displaying medical documents and providing auditors access to relevant medical records for insurance claims involves designing a secure and efficient system. Here's a list of React components and other elements that you may need to build such a UI:


1. Filter Component: Enables users to filter records by various attributes like date, patient name, or insurance claim details.
2. User Profile Component: Allows users to view and edit their profiles and preferences.
3. Access Logs Component: Displays access logs and audit trails for auditors and administrators.
   - **Audit Trails**: Display a history of actions taken on each medical document, including who accessed it and when.
4. Usability Testing Component: Used internally for conducting usability tests and collecting user feedback.
5. Compliance Indicator Component: Indicates compliance status for medical records and documents.
6. Various bugs
7. Pagination: If there are many records, pagination components allow users to navigate through multiple pages of records.
8. Access Control: Components for managing access control lists (ACLs) or permissions to define which auditors can access specific records.


### ORACLE

Oracle JET (JavaScript Extension Toolkit) is a collection of open source JavaScript libraries (Preact or Knockout based architectures) along with a set of Oracle contributed JavaScript libraries

1. Virtual DOM Architecture - Preact and typescript
2. MVVM Architecture - Knockout

Cookbook

The "JET Cookbook" is a resource provided by Oracle Corporation to help developers working with Oracle JET in building web and mobile applications. The JET Cookbook is essentially a collection of practical code examples, tutorials, and best practices for using Oracle JET's JavaScript and CSS libraries

* Designed, implemented, and tested Preact Link, Image, Menu data driven components.
* Implemented Oracle CorePack cookbook build commands and site.
* Reviewed Oracle JET Security release and improved XSS, CSP, 3rd party, fortify, and companion audits, JET Audit Framework
* Identified and reviewed security vulnerability issues and submitted reports before every JET release.
* Developed typography, text interpolation & custom hooks.


### SIEMENS

* Designed and Implemented parts of IPORT Application which includes Siemens internal organization tree,
* employee and delivery management.
* Created custom reusable components for IPORT.
* Optimized the application overall performance.

### IBM

* Implemented the complete UI with multilingual support, built-in live person, NPS in IBM Watson desk app.
* Implemented the multi-screen interface, including login for the Cognitive Solution application.
* Built a NodeJS app for monitoring Watson APIs.

## Tools used

### Performance monitoring tools

1. **Chrome DevTools**:
   - **Performance Tab**: Network throttling, CPU throttling - technique used to intentionally limit or reduce the speed and quality of a network connection for testing, optimization, or simulation purposes. It involves artificially decreasing the available network bandwidth, increasing latency, and introducing packet loss to mimic conditions similar to those encountered in real-world, often suboptimal, network environments.

2. **React Profiler**:
   - React Profiler is a built-in tool for React developers. It helps you analyze the component rendering times, identify re-renders, and pinpoint performance issues. 
- Flamegraph - why did this render, rendered at time
- Ranked
- Timeline

3. **Lighthouse**:
   - Lighthouse is an open-source tool for auditing and improving web page quality. It evaluates your application's performance, accessibility, best practices, and more. Lighthouse is available in Chrome DevTools and as a standalone tool.

- it shows Performance, accessibility, SEO,  Best Practice, Progressive Web APP 

- Under performance - perofrmance score will be calculated, first contentful paint, Largest contentful paint, Cumulative layout shift, speed index, it shows ooportunities to improve

4. **Web Vitals**:
   - Web Vitals are a set of user-centric metrics introduced by Google that measure key aspects of web performance. Tools like Web Vitals extensions for browsers help you monitor and improve metrics like Largest Contentful Paint (LCP) < 2.5 seconds, First Input Delay (FID) < 100 milliseconds, and Cumulative Layout Shift (CLS) <0.1

5. **Performance Budgeting**:
   - Establishing a performance budget is an effective way to track and limit the size and number of assets (e.g., JavaScript, CSS, images) your application loads. Tools like Webpack Bundle Analyzer and Source Map Explorer can help you analyze bundle sizes and enforce budget limits.


```javascript
const webpack = require('webpack');

module.exports = {
  // Other Webpack configuration settings

  performance: {
    hints: process.env.NODE_ENV === 'production' ? 'warning' : false,
    maxAssetSize: 250000, // 250 KB (in bytes)
    maxEntrypointSize: 250000, // 250 KB (in bytes)

  },

  optimization: {
    usedExports: true, // Enable the usedExports optimization
  },
  plugins: [
    // Other plugins
    new BundleAnalyzerPlugin(), // Optional: Generates a bundle report for analysis
  ],
};
```

6. **React DevTools**:
   - React DevTools, a browser extension, provides insights into the component tree, state, and props of your React application. It's valuable for debugging and optimizing React-specific aspects of your application.

7. **Third-Party Performance Tools**:
   - Tools like Pingdom, GTmetrix, and WebPageTest allow you to analyze your web application's performance from external perspectives. They provide insights into loading times, asset sizes, and server response times.

8. **Webpack Analyzers**:
   - Tools like Webpack Bundle Analyzer and source-map-explorer can help you visualize and analyze the size and dependencies of your JavaScript bundles.

### Security auditing tools

Performing security auditing in a React application is crucial to identify and mitigate potential security vulnerabilities. There are several tools and resources available for security auditing in React applications:

1. **Static Code Analysis Tools:**
   - ESLint: A popular JavaScript linter that can be extended with security-related rules.
   - TSLint: Linter for TypeScript code that includes security-focused rules.

eslint-plugin-security && eslint-plugin-xss

```jsx
no-eval: To prevent the use of eval(), which can introduce security vulnerabilities.
no-inner-declarations: To prevent variable or function declarations within a block.
no-new-func: To disallow the use of the Function constructor.
```

2. **Dependency Scanning Tools:**
   - npm audit A built-in tool for auditing Node.js packages and identifying known vulnerabilities.
   - Snyk A tool to identify and fix security vulnerabilities in open-source dependencies.

3. **Security Testing Tools:**
   - OWASP ZAP: An open-source penetration testing tool for finding vulnerabilities in web applications.
   - Fortify - Static code analysis tool which lists down all vulnerabilties and possible fix
   - JAF - JET Audit framework

4. **Dynamic Application Security Testing (DAST) Tools:**
   - [Burp Suite](https://portswigger.net/burp): A security testing tool for scanning web applications for vulnerabilities.
   - [Netsparker](https://www.netsparker.com/): A web application security scanner that can identify security flaws.

5. **Security Headers Analysis:**
   - [SecurityHeaders.io](https://securityheaders.com/): An online tool to analyze HTTP response headers for security issues.
   - [Mozilla Observatory](https://observatory.mozilla.org/): An online scanner that checks for various security headers and configurations.

6. **Content Security Policy (CSP) Testing:**
   - CSP Evaluator A tool to evaluate your website's Content Security Policy.
   - CSP Builder: A tool to help generate Content Security Policy headers.

7. **Secure Coding Guides and Checklists:**
   - OWASP Top Ten The top ten web application security risks.
   
8. **Code Quality and Best Practices Tools:**
   - SonarQube A code quality and security analysis tool that supports multiple languages.
 
9. **Secure Authentication Libraries:**
    - Use libraries like [Auth0](https://auth0.com/), [Okta](https://www.okta.com/), or [Firebase Authentication](https://firebase.google.com/docs/auth) for secure user authentication and authorization.


### Testing

### GIT

### git pull 
fetches changes from a remote repository and merges them into the current branch.

### git fetch
 only fetches changes from a remote repository but does not perform the merge. It allows you to see what changes are available before merging.

### git cherrypick

"cherry-picking" refers to the process of selecting and applying a specific commit from one branch to another. It allows you to take a single commit (or a range of commits) from one branch and apply it to another branch. This can be useful when you want to bring in a specific change from one branch without merging the entire branch.

```jsx 
git cherry-pick <commit-SHA>
```

## 2. Describe your recent project experience

### detail only if needed 
As you know I worked for Optum Insights recently and they handle medical records and data. One of the key services is to offer solution to bills and claim management. our design team designed a portal for users to track medical records that are relevant to claims, view medical history.

**Company intro**
* As you know I worked for Optum Insights recently and they handle medical records and data. our design team designed a portal for our client to track records that are relevant to claims, and medical history.

**Project overview**
* Our Project consists of front end, backend team and we worked closely with product team to deliver the solution
* I'm part of the front end team, we're responsible for building front end web interfaces usign React, Redux consuming the api backend team provide us
* since much of the work happen parallel,  we first create a confluence wiki which has api design of our component and share across team to first agree upon. 
* we initially test the sample data from api using  postman. 
* our api services are written in Java we use Jenkins for scheduling automated build jobs. 
* Everyone on our team can pick up a diverse range of ticket that would touch upon many layers of services which is good for us to get that exposure.
* I touched portions of our application including working on NodeJs, Jenkins but i spent most of my time working on React. 

**React**
* One area of my work which is particularly challenging which was improving performance optimization which includes using 
* React profiling tools - Review the component tree and minimize unnecessary renders by using React.memo or PureComponent to prevent re-rendering when props and state haven't changed.
* lazy loading and code splitting using React's Suspense and React.lazy which reduces the initial bundle size and speeds up the initial load time.
* chrome dev tools - to identify and address memory leaks and inefficient memory usage.
* used webpack-bundle-analyzer -to visualize the size of your bundles and identify which modules contribute the most to the bundle size
* Documented performance best practices

**deploy and delivery**
* we do bi weekly deploy
* each team had a product manager who would work closely with the engineering manager who would create sprints.
* we had daily standups, weekly product sync that my manager is a part of
* we groom tickets every two weeks
* then we have retrospective at the end of the sprint
* our project is about to release beta in few days


---

**Interviewer**: Can you please tell me about your experience as a Senior Front End Developer?

**You**: Absolutely. With 7.5 years of experience in JavaScript and TypeScript, I've been fortunate to work on various challenging projects. For the past 4 years, my focus has been on React, Redux, and utilizing advanced concepts like `useCallback`, `useMemo`, and React hooks.

**Interviewer**: That's impressive! Could you share more about a recent project you've worked on?

**You**: Certainly. Recently, I was part of a team that developed a user-friendly UI for a medical document management system. This project was critical for healthcare professionals who needed to access and review medical documents efficiently and securely.

**Interviewer**: What were your responsibilities on that project?

**You**: My responsibilities included designing and implementing the front-end architecture using React. We aimed for a responsive and intuitive user interface to ensure ease of use for healthcare providers. I made extensive use of `useCallback` and `useMemo` hooks to optimize performance and reduce unnecessary rendering.

**Interviewer**: Can you elaborate on how you used `useCallback` and `useMemo` in this project?

**You**: Certainly. We had dynamic data filters and document search functionalities that required precise user interactions. I used `useCallback` to memoize event handlers, ensuring they were stable across renders. Additionally, `useMemo` played a crucial role in caching filtered document lists, enhancing the application's speed and responsiveness.

**Interviewer**: How did you approach state management for such a complex UI?

**You**: State management was pivotal for this project. We leveraged Redux to maintain a centralized state, ensuring data consistency and traceability. I was responsible for designing Redux stores, defining actions, and creating reducers. This approach simplified data flow and eased collaboration among team members.

**Interviewer**: How did you address accessibility in a project focused on medical documents?

**You**: Accessibility was a top priority. I followed best practices, including semantic HTML elements and ARIA attributes, to make the UI compliant with accessibility standards. Additionally, we conducted extensive accessibility testing and worked closely with a dedicated accessibility specialist to ensure that healthcare professionals could efficiently navigate and interact with medical documents.

**Interviewer**: Impressive work! Have you encountered any challenges during this project?

**You**: One of the significant challenges was optimizing the performance of document rendering, especially for large files. We employed various techniques, such as lazy loading and asynchronous loading, to ensure that medical documents loaded swiftly and efficiently, even on low-bandwidth connections.

**Interviewer**: That's commendable problem-solving. What keeps you motivated to work on such projects?

**You**: Projects like these, which have a direct impact on improving healthcare delivery, are incredibly motivating. The dynamic nature of the front-end landscape, coupled with React's evolving ecosystem, keeps me engaged and passionate about continually enhancing my skills and delivering exceptional user experiences.

---

