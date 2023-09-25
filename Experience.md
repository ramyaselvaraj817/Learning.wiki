## 1. Work Experience

### OPTUM INSIGHTS: Healthcare and Technology space

1. user-friendly UI ( MediConnect ) for browsing and displaying medical documents stored within Optum Insight's storage service
2. providing auditors access to medical records that are relevant to insurance claims.
3. Document Management System, implemented a feature for users to view, upload, and delete documents with permission-based access and authorization.

Manager: Dan Bulzarik, team: Geo Min, Jay Park

Optum serves customers through three businesses: Optum Health, Optum Insight and Optum Rx.

Location : North Carolina

Project Components

Creating a user-friendly UI for displaying medical documents and providing auditors access to relevant medical records for insurance claims involves designing a secure and efficient system. Here's a list of React components and other elements that you may need to build such a UI:

1. **React Components**:

   - **Document Viewer**: A component to display medical documents, supporting various formats such as PDF, images, and text. Consider using libraries like `react-pdf`, `react-image-gallery`, or custom components.

   - **Search and Filter**: Components for searching and filtering medical records based on various criteria like patient name, date, diagnosis, etc.

   - **Pagination**: If there are many records, pagination components allow users to navigate through multiple pages of records.

   - **Document Upload**: A component for uploading new medical documents to the system.

   - **User Authentication**: Components for user login and authentication to ensure that only authorized auditors can access the records.

   - **User Profile**: A user profile component to manage auditor details, preferences, and permissions.

   - **Access Control**: Components for managing access control lists (ACLs) or permissions to define which auditors can access specific records.

   - **Document Metadata**: Components to display additional metadata about each medical document, such as the patient's name, date of service, and diagnosis.

   - **Comments and Notes**: Components to add and view comments or notes related to each medical document, allowing auditors to leave comments or annotations.

   - **Audit Trails**: Display a history of actions taken on each medical document, including who accessed it and when.

   - **Notifications**: Components to display notifications or alerts to auditors regarding important updates or changes to documents.

   - **Dashboard**: If necessary, a dashboard summarizing key information related to insurance claims, document access, and progress.

### ORACLE

Oracle JET (JavaScript Extension Toolkit) is a collection of open source JavaScript libraries (Preact or Knockout based architectures) along with a set of Oracle contributed JavaScript libraries

1. Virtual DOM Architecture - Preact and typescript
2. MVVM Architecture - Knockout

Cookbook

The "JET Cookbook" is a resource provided by Oracle Corporation to help developers working with Oracle JET in building web and mobile applications. The JET Cookbook is essentially a collection of practical code examples, tutorials, and best practices for using Oracle JET's JavaScript and CSS libraries

* Designed, implemented, and tested Preact Link, Image, Menu data driven components.
* Implemented Oracle CorePack cookbook build commands and site.
* Reviewed Oracle JET Security release and improved XSS, CSP, 3rd party, fortify, and companion audits.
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

## 2. Describe your recent project experience


### detail only if needed 
As you know I worked for Optum Insights recently and they handle medical records and data. One of the key services is to offer solution to bills and claim management. our design team designed a portal for users to track medical records that are relevant to claims, view medical history.

**Company intro**
* As you know I worked for Optum Insights recently and they handle medical records and data. our design team designed a portal for our client to track records that are relevant to claims, and medical history.

**Project overview**
* Our Project consists of front end, backend team and we worked closely with product team to deliver the solution
* I'm part of the front end team, we're responsible for building front end web interfaces usign React, Redux consuming the api backend team provide us
* since much of the work happen parallel,  we first create a wiki which has api design of our component and share across team to first agree upon. 
* we initially test the sample data from api using  postman. 
* our api services are written in NodeJS we use Jenkins for scheduling automated build jobs. 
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

Certainly, here's how you could present your experience as a Senior Front End Developer with 7.5 years of experience in JavaScript and TypeScript, including 4 years of working with React, Redux, useCallback, useMemo, hooks, and recent experience working on a user-friendly UI project for displaying medical documents to an interviewer:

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

