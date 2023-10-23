### 1. To create a React project where one component fetches data from the API and other components display the data in a table format and a dropdown for selecting years, you can follow these steps:

 Set up your project structure with the following components:

- `App.js`: The main component that fetches data from the API and manages the selected year state.
- `DataTable.js`: A component that displays the data in a table format.
- `YearDropdown.js`: A component that displays the list of unique years in a dropdown.

Here's the code for each of these components:

**App.js**

```jsx
import React, { useState, useEffect } from 'react';
import axios from 'axios';
import DataTable from './DataTable';
import YearDropdown from './YearDropdown';

function App() {
  const [data, setData] = useState([]);
  const [selectedYear, setSelectedYear] = useState(null);
  const [uniqueYears, setUniqueYears] = useState([]);

  useEffect(() => {
    fetchData();
  }, []);

  const fetchData = async () => {
    try {
      const response = await axios.get(
        'https://datausa.io/api/data?drilldowns=State&measures=Population'
      );
      const rawData = response.data.data;

      // Extract unique years from the data
      const yearsSet = new Set(rawData.map((item) => item['Year']));
      const yearsArray = Array.from(yearsSet);

      setUniqueYears(yearsArray);
      setSelectedYear(yearsArray[0]); // Set the initial selected year
      setData(rawData);
    } catch (error) {
      console.error('Error fetching data:', error);
    }
  };

  return (
    <div className="App">
      <h1>Population Data by State</h1>
      <YearDropdown
        selectedYear={selectedYear}
        uniqueYears={uniqueYears}
        setSelectedYear={setSelectedYear}
      />
      <DataTable data={data} selectedYear={selectedYear} />
    </div>
  );
}

export default App;
```

**DataTable.js**

```jsx
import React from 'react';

function DataTable({ data, selectedYear }) {
  // Filter data based on the selected year
  const filteredData = data.filter((item) => item['Year'] === selectedYear);

  return (
    <table>
      <thead>
        <tr>
          <th>State</th>
          <th>Population</th>
        </tr>
      </thead>
      <tbody>
        {filteredData.map((item) => (
          <tr key={item['ID State']}>
            <td>{item['State']}</td>
            <td>{item['Population']}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}

export default DataTable;
```

**YearDropdown.js**

```jsx
import React from 'react';

function YearDropdown({ selectedYear, uniqueYears, setSelectedYear }) {
  const handleYearChange = (event) => {
    setSelectedYear(event.target.value);
  };

  return (
    <div>
      <label htmlFor="yearDropdown">Select Year: </label>
      <select id="yearDropdown" value={selectedYear} onChange={handleYearChange}>
        {uniqueYears.map((year) => (
          <option key={year} value={year}>
            {year}
          </option>
        ))}
      </select>
    </div>
  );
}

export default YearDropdown;
```

In this code, we first fetch the data from the API in the `App` component and extract unique years from it. The `YearDropdown` component displays the unique years in a dropdown, and the `DataTable` component filters the data based on the selected year and displays it in a table. The initial selected year is set to the first available year in the data.
 
### 2. Display Nested Tree Data with style

```jsx
import React, { useState, useEffect } from "react";

const DisplayNestedTree = ({ data, depth }) => {
  const [expanded, setIsExpanded] = useState(false);
  return (
    <ul style={{ paddingLeft: `${depth * 20}px` }}>
      {data.map((item, index) => (
        <>
          <button
            onClick={() => setIsExpanded(!expanded)}
            style={{ cursor: "pointer" }}
          >
            <li key={index}>
              {item.children.length > 0 && "+"}
              {item.name}
            </li>
          </button>
          <div>
            {expanded && item.children.length > 0 && (
              <DisplayNestedTree data={item.children} depth={depth + 1} />
            )}
          </div>
        </>
      ))}
    </ul>
  );
};

const NestedTree = () => {
  const nestedObj = {
    name: "Root",
    children: [
      {
        name: "Node 1",
        children: [
          {
            name: "Node 1.1",
            children: [
              {
                name: "Node 1.1.1",
                children: [],
              },
              {
                name: "Node 1.1.2",
                children: [],
              },
            ],
          },
          {
            name: "Node 1.2",
            children: [],
          },
        ],
      },
      {
        name: "Node 2",
        children: [
          {
            name: "Node 2.1",
            children: [],
          },
        ],
      },
    ],
  };

  const [data, setData] = useState(nestedObj);

  return <DisplayNestedTree data={data.children} depth={1} />;
};

```

### 3. Display nested data structure without styles

```jsx
import React, { useState, useEffect } from "react";

const DisplayChildren = ({ items }) => {
  return (
    <div>
      {items.map((item) => (
        <div key={Math.random()}>
          {item.name}
          {item.children && <DisplayChildren items={item.children} />}
        </div>
      ))}
    </div>
  );
};
const TreeNew = () => {
  const nestedData = [
    {
      name: "tree1",
      children: [
        {
          name: "childrecord1",
          children: [
            {
              name: "nestedChild1",
            },
          ],
        },
        {
          name: "childrecord2",
          children: [
            {
              name: "nestedChild2",
            },
          ],
        },
      ],
    },
    {
      name: "tree2",
      children: [
        {
          name: "childrecord1.1",
          children: [
            {
              name: "nestedChild1.1",
            },
          ],
        },
        {
          name: "childrecord2.1",
          children: [
            {
              name: "nestedChild2.1",
            },
          ],
        },
      ],
    },
  ];

  return (
    <div>
      {nestedData.map((entry) => (
        <DisplayChildren key={Math.random()} items={entry.children} />
      ))}
    </div>
  );
};

export default TreeNew;
```

### 4. useDebounce

### InputDelay component

```jsx
import React, { useState, useEffect } from "react";
import useDebounce from "./useDebounce";

const InputDelay = () => {
  const [value, setValue] = useState("");
  const debouncedInput = useDebounce(value);

  const handleInputChange = (event) => {
    setValue(event.target.value);
  };

  useEffect(() => {
    console.log(`Debounced Input: ${JSON.stringify(debouncedInput)}`);
  }, [debouncedInput]);

  return (
    <>
      <label htmlFor="textInput">Search </label>
      <input
        style={{ padding: `5px` }}
        id="textInput"
        type="text"
        placeholder="write here.."
        onChange={handleInputChange}
      />
    </>
  );
};

export default InputDelay;

```

### useDebounce

```jsx

import React, { useState, useEffect } from "react";

const useDebounce = (input, delay = 1000) => {
  const [debouncedValue, setDebouncedValue] = useState(input);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(input), delay);
    return () => {
      clearTimeout(timer);
    };
  }, [input, delay]);

  return debouncedValue;
};
export default useDebounce;

```

### 5. Multi dropdown

```jsx
import React, { useState } from "react";

const countries = [
  { name: "India", value: "IN", cities: ["Delhi", "Mumbai"] },
  { name: "Pak", value: "PK", cities: ["Lahore", "Karachi"] },
  { name: "Bangladesh", value: "BG", cities: ["Dhaka", "Chittagong"] },
];

const MultiDropdown = () => {
  const [countriesData, setCountriesData] = useState(countries);
  const [selectedCountry, setSelectedCountry] = useState(null);

  const handleCountryChange = (event) => {
    setSelectedCountry(event.target.value);
    console.log(event.target.value);
  };

  return (
    <>
      <select onChange={handleCountryChange}>
        {countriesData.map((country) => (
          <option key={country.value} value={country.value}>
            {country.name}
          </option>
        ))}
      </select>

      {selectedCountry && (
        <select>
          {countriesData
            .filter((country) => country.value === selectedCountry)[0]
            .cities?.map((city, index) => (
              <option key={index}>{city}</option>
            ))}
        </select>
      )}
    </>
  );
};

export default MultiDropdown;


```

### 6. use styled components and useContext

To add themes to a React project and share them via `useContext`, and to style the entire page using a style library, you can follow these steps:

1. **Setup Your React Project**:

   Make sure you have a React project set up. You can use Create React App or set up a project manually.

2. **Install a Style Library**:

   Choose a CSS-in-JS library like `styled-components` or `emotion` to style your components and the entire page. Install it using npm or yarn:

   ```bash
   npm install styled-components
   # or
   yarn add styled-components
   ```

3. **Create Theme Files**:

   Create theme files for your different themes inside a `themes` folder as shown earlier in my previous response. For example, you can create `lightTheme.js` and `darkTheme.js` files.

4. **Define the Themes**:

   Define your theme objects in the theme files with the CSS variables or styling properties you want to use:

   ```jsx
   // themes/lightTheme.js

   const lightTheme = {
     primaryColor: 'blue',
     secondaryColor: 'green',
   };

   export default lightTheme;
   ```

   ```jsx
   // themes/darkTheme.js

   const darkTheme = {
     primaryColor: 'black',
     secondaryColor: 'gray',
   };

   export default darkTheme;
   ```

5. **Create a `ThemeProvider`**:

   Create a `ThemeProvider` component that uses `useContext` to provide the theme and styling library to its child components:

   ```jsx
   // ThemeContext.js

   import React, { createContext, useContext, useState } from 'react';
   import styled, { ThemeProvider as StyledThemeProvider } from 'styled-components';
   import lightTheme from './themes/lightTheme';
   import darkTheme from './themes/darkTheme';

   const ThemeContext = createContext();

   export function useTheme() {
     return useContext(ThemeContext);
   }

   export function ThemeProvider({ children }) {
     const [theme, setTheme] = useState(lightTheme);

     const toggleTheme = () => {
       setTheme(theme === lightTheme ? darkTheme : lightTheme);
     };

     return (
       <ThemeContext.Provider value={{ theme, toggleTheme }}>
         <StyledThemeProvider theme={theme}>{children}</StyledThemeProvider>
       </ThemeContext.Provider>
     );
   }
   ```

   In this example, we're using `styled-components` to create a `ThemeProvider` and provide the current theme to styled components.

6. **Wrap Your App with the `ThemeProvider`**:

   Wrap your entire app with the `ThemeProvider` component in your `index.js` file or the entry point of your application:

   ```jsx
   // index.js

   import React from 'react';
   import ReactDOM from 'react-dom';
   import App from './App';
   import { ThemeProvider } from './ThemeContext';

   ReactDOM.render(
     <React.StrictMode>
       <ThemeProvider>
         <App />
       </ThemeProvider>
     </React.StrictMode>,
     document.getElementById('root')
   );
   ```

7. **Style Components**:

   You can now use `styled-components` or your chosen CSS-in-JS library to style your components and the entire page using the current theme. For example:

   ```jsx
   // ExampleComponent.js

   import React from 'react';
   import styled from 'styled-components';
   import { useTheme } from './ThemeContext';

   const StyledComponent = styled.div`
     color: ${(props) => props.theme.primaryColor};
     background-color: ${(props) => props.theme.secondaryColor};
   `;

   function ExampleComponent() {
     const { theme, toggleTheme } = useTheme();

     return (
       <div>
         <button onClick={toggleTheme}>Toggle Theme</button>
         <StyledComponent>This is a themed component.</StyledComponent>
       </div>
     );
   }

   export default ExampleComponent;
   ```

   In this example, the `StyledComponent` uses the `theme` provided by `styled-components` to apply the appropriate styles based on the current theme.

Now you have themes and styling applied to your React components and the entire page using the `ThemeProvider` and `styled-components`. You can toggle themes by calling the `toggleTheme` function from the context.

### 7. Modal component

To create a reusable Modal component in React, you can define a functional component that accepts props for customization. Here's an example of a reusable Modal component:

```jsx
import React, { useState } from 'react';
import './Modal.css'; // Import your CSS for styling the modal

function Modal({ isOpen, onClose, title, children }) {
  return (
    <>
      {isOpen && (
        <div className="modal-overlay">
          <div className="modal">
            <div className="modal-header">
              <h2>{title}</h2>
              <button className="modal-close" onClick={onClose}>
                &times;
              </button>
            </div>
            <div className="modal-content">{children}</div>
          </div>
        </div>
      )}
    </>
  );
}

export default Modal;
```

To use this reusable Modal component in your application, import it and include it where needed, passing the necessary props:

```jsx
import React, { useState } from 'react';
import Modal from './Modal';

function App() {
  const [isModalOpen, setIsModalOpen] = useState(false);

  const openModal = () => {
    setIsModalOpen(true);
  };

  const closeModal = () => {
    setIsModalOpen(false);
  };

  return (
    <div>
      <button onClick={openModal}>Open Modal</button>
      <Modal
        isOpen={isModalOpen}
        onClose={closeModal}
        title="My Modal"
      >
        <p>This is the content of the modal.</p>
        <button onClick={closeModal}>Close</button>
      </Modal>
    </div>
  );
}

export default App;
```

In this example, we use the Modal component by passing the `isOpen`, `onClose`, and `title` props, as well as the content as children. The modal can be controlled by the `isModalOpen` state and closed using the `closeModal` function.

### 8. Modal with Portal

Using portals in React is particularly useful when creating modals because it allows you to render the modal content outside the normal component hierarchy while still maintaining the desired behavior and styling. Here's an example of how to create a simple modal using portals in React:

1. **Create a Modal Component**:

   First, create a Modal component that will be used to display the modal content. This component should accept props for controlling its visibility and content.

   ```jsx
   import React from 'react';
   import ReactDOM from 'react-dom';

   const Modal = ({ isOpen, onClose, children }) => {
     if (!isOpen) return null;

     return ReactDOM.createPortal(
       <div className="modal-overlay">
         <div className="modal">
           <button className="modal-close" onClick={onClose}>&times;</button>
           {children}
         </div>
       </div>,
       document.getElementById('modal-root')
     );
   };

   export default Modal;
   ```

   In this example, the Modal component accepts the `isOpen` prop to control its visibility, an `onClose` prop to handle closing the modal, and the modal content as `children`. It uses `ReactDOM.createPortal` to render the modal content into a separate DOM element with the id `'modal-root'`.

2. **Create a Root Element for the Modal**:

   In your HTML file (e.g., `public/index.html`), create a root element with the id `'modal-root'`. This is where the modal content will be rendered.

   ```html
   <div id="modal-root"></div>
   ```

### Modal with Styles
```jsx
import React, { useState } from 'react';

// Basic CSS for the modal (you can customize this)
const modalStyles = {
  overlay: {
    position: 'fixed',
    top: 0,
    left: 0,
    right: 0,
    bottom: 0,
    backgroundColor: 'rgba(0, 0, 0, 0.5)',
    display: 'flex',
    justifyContent: 'center',
    alignItems: 'center',
  },
  modal: {
    backgroundColor: '#fff',
    borderRadius: '5px',
    padding: '20px',
    boxShadow: '0 2px 4px rgba(0, 0, 0, 0.2)',
    maxWidth: '80%',
  },
};

const Modal = ({ isOpen, onClose, children }) => {
  if (!isOpen) return null;

  return (
    <div style={modalStyles.overlay}>
      <div style={modalStyles.modal}>
        <button onClick={onClose} style={{ float: 'right', cursor: 'pointer' }}>
          Close
        </button>
        {children}
      </div>
    </div>
  );
};

export default function App() {
  const [isModalOpen, setIsModalOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setIsModalOpen(true)}>Open Modal</button>
      <Modal isOpen={isModalOpen} onClose={() => setIsModalOpen(false)}>
        <h2>Modal Content</h2>
        <p>This is the content of the modal.</p>
      </Modal>
    </div>
  );
}
```
### 9. Pagination

Creating a pagination component in React is a common task when dealing with large sets of data. Here, I'll show you how to create a basic pagination component using sample API data. For this example, I'll use the `jsonplaceholder.typicode.com` API, which provides sample data.

First, make sure you have React installed in your project. If not, you can create a new React app using Create React App or set up a React project manually.

1. **Fetch Sample Data**:

   Fetch sample data from an API using `fetch` or any HTTP client library. Here's an example using `fetch`:

   ```javascript
   // Sample API URL
   const apiUrl = 'https://jsonplaceholder.typicode.com/posts';

   // Fetch data from the API
   async function fetchSampleData() {
     try {
       const response = await fetch(apiUrl);
       const data = await response.json();
       return data;
     } catch (error) {
       console.error('Error fetching data:', error);
       return [];
     }
   }
   ```

2. **Create Pagination Component**:

   Create a Pagination component that takes the fetched data and renders it based on the current page and items per page. Here's a simple example of a Pagination component:

   ```jsx
   import React, { useEffect, useState } from 'react';

   function Pagination() {
     const [data, setData] = useState([]);
     const [currentPage, setCurrentPage] = useState(1);
     const [itemsPerPage] = useState(10);

     useEffect(() => {
       async function fetchData() {
         const sampleData = await fetchSampleData();
         setData(sampleData);
       }
       fetchData();
     }, []);

     // Calculate the current data to display based on the current page and items per page
     const indexOfLastItem = currentPage * itemsPerPage;
     const indexOfFirstItem = indexOfLastItem - itemsPerPage;
     const currentData = data.slice(indexOfFirstItem, indexOfLastItem);

     // Handle page change
     const paginate = (pageNumber) => {
       setCurrentPage(pageNumber);
     };

     return (
       <div>
         <ul>
           {currentData.map((item) => (
             <li key={item.id}>{item.title}</li>
           ))}
         </ul>
         <ul className="pagination">
           {Array.from({ length: Math.ceil(data.length / itemsPerPage) }).map(
             (_, index) => (
               <li key={index} onClick={() => paginate(index + 1)}>
                 {index + 1}
               </li>
             )
           )}
         </ul>
       </div>
     );
   }

   export default Pagination;
   ```

3. **Style the Pagination Component**:

   Style the Pagination component as needed using CSS or a CSS-in-JS library.

4. **Use the Pagination Component**:

   Use the Pagination component within your main application component or page where you want to display the paginated data.

   ```jsx
   import React from 'react';
   import Pagination from './Pagination';

   function App() {
     return (
       <div>
         <h1>Pagination Example</h1>
         <Pagination />
       </div>
     );
   }

   export default App;
   ```
### 10. pagination with css

```jsx
import React, { useState, useEffect } from "react";

const Pagination = () => {
  const [data, setData] = useState([]);
  const [itemsPerPage, setItemsPerPage] = useState(5);
  const [currentPage, setCurrentPage] = useState(1);

  useEffect(() => {
    fetchData();
  }, []);

  const fetchData = async () => {
    const rawData = await fetch("https://dummyjson.com/products");
    const response = await rawData.json();
    setData(response.products);

    console.log(response.products);
  };

  const paginate = (index) => {
    setCurrentPage(index);
  };

  const lastIndex = currentPage * itemsPerPage;
  const firstIndex = lastIndex - itemsPerPage;
  const currentData = data.slice(firstIndex, lastIndex);

  return (
    <div>
      <h2>Pagination</h2>
      <ul>
        {currentData.map((item) => (
          <li
            key={item.id}
            style={{
              display: "flex",
              flexDirection: "column",
              alignItems: "center",
            }}
          >
            <img
              style={{ width: "200px", height: "150px" }}
              src={item.images[0]}
              alt={item.brand}
            />
            <p>{item.title}</p>
          </li>
        ))}
      </ul>
      <ul style={{ display: "flex", justifyContent: "center" }}>
        {Array.from({ length: Math.ceil(data.length / itemsPerPage) }).map(
          (_, index) => (
            <li
              style={{ padding: "10px", cursor: "pointer" }}
              onClick={() => paginate(index + 1)}
            >
              {index + 1}
            </li>
          )
        )}
      </ul>
    </div>
  );
};

export default Pagination;


```

### 11. Progress bar

To create a simple progress bar in JavaScript, you can use HTML, CSS, and JavaScript. Here's an example of how to create a basic progress bar that increments over time:

HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css">
    <title>Progress Bar</title>
</head>
<body>
    <div class="progress-container">
        <div class="progress-bar" id="progress-bar"></div>
    </div>
    <button onclick="startProgress()">Start Progress</button>
    <script src="script.js"></script>
</body>
</html>
```

CSS (styles.css):

```css
body {
    font-family: Arial, sans-serif;
    text-align: center;
    margin: 50px;
}

.progress-container {
    width: 300px;
    height: 20px;
    background-color: #eee;
    border: 1px solid #ccc;
    overflow: hidden;
    margin: 0 auto;
}

.progress-bar {
    width: 0;
    height: 100%;
    background-color: #0073e6;
    transition: width 0.3s;
}

button {
    padding: 10px 20px;
    background-color: #0073e6;
    color: white;
    border: none;
    cursor: pointer;
}
```

JavaScript (script.js):

```javascript
function startProgress() {
    const progressBar = document.getElementById('progress-bar');
    let width = 0;

    const interval = setInterval(function () {
        if (width >= 100) {
            clearInterval(interval);
        } else {
            width++;
            progressBar.style.width = width + '%';
        }
    }, 30);
}
```

### 12. Progress Bar React

In a React application, you can create a progress bar using state and a `setInterval` to update the progress over time. Here's a simple example of a progress bar component in React:

```jsx
import React, { useState, useEffect } from 'react';

function ProgressBar() {
  const [progress, setProgress] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      if (progress < 100) {
        setProgress(progress + 1);
      } else {
        clearInterval(interval);
      }
    }, 50);

    return () => clearInterval(interval);
  }, [progress]);

  return (
    <div className="progress-container">
      <div className="progress-bar" style={{ width: `${progress}%` }}>
        {progress}%
      </div>
    </div>
  );
}

export default ProgressBar;
```

### 13. Timer component
### 14. Star rating
You can create a simple star rating component in React using icons or CSS. Here's an example using CSS for a basic star rating component:

```jsx
import React, { useState } from 'react';
import './StarRating.css'; // Import your CSS file

function StarRating() {
  const [rating, setRating] = useState(0);

  const handleRatingClick = (value) => {
    setRating(value);
  };

  return (
    <div className="star-rating">
      {[1, 2, 3, 4, 5].map((value) => (
        <span
          key={value}
          className={`star ${value <= rating ? 'active' : ''}`}
          onClick={() => handleRatingClick(value)}
        >
          &#9733; {/* Unicode character for a star */}
        </span>
      )}
      <p>Your Rating: {rating} Stars</p>
    </div>
  );
}

export default StarRating;
```

Remember to create a CSS file (e.g., `StarRating.css`) to define the styles for the star rating component. Here's an example of what the CSS might look like:

```css
.star-rating {
  display: flex;
  align-items: center;
}

.star {
  cursor: pointer;
  font-size: 24px;
  margin: 0 5px;
}

.star.active {
  color: gold;
}
```

### 15. Search and filter  - typeahead and debounce
### 16. Infinite nested comments
### 17. Todo App

Certainly! Here's a simple Todo app in React with add and delete functionality:

```jsx
import React, { useState } from 'react';

function TodoApp() {
  const [todos, setTodos] = useState([]);
  const [newTodo, setNewTodo] = useState('');

  const handleAddTodo = () => {
    if (newTodo) {
      setTodos([...todos, newTodo]);
      setNewTodo('');
    }
  };

  const handleDeleteTodo = (index) => {
    const updatedTodos = todos.filter((_, i) => i !== index);
    setTodos(updatedTodos);
  };

  return (
    <div>
      <h1>Simple Todo App</h1>
      <div>
        <input
          type="text"
          value={newTodo}
          onChange={(e) => setNewTodo(e.target.value)}
          placeholder="Add a new todo"
        />
        <button onClick={handleAddTodo}>Add</button>
      </div>
      <ul>
        {todos.map((todo, index) => (
          <li key={index}>
            {todo}
            <button onClick={() => handleDeleteTodo(index)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default TodoApp;
```


### 18. Infinite Scrolling
### 19. Registration form - with name, password, date and other inputs - display the same

Creating a complete registration form in React with multiple input fields is a multi-step process. Here's a simplified example of how to create a registration form with name, password, date, and other inputs and display the entered data:

```jsx
import React, { useState } from 'react';

function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: '',
    password: '',
    dob: '',
    email: '',
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData({
      ...formData,
      [name]: value,
    });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    // You can perform further actions with formData, such as sending it to a server
    console.log(formData);
  };

  return (
    <div>
      <h2>Registration Form</h2>
      <form onSubmit={handleSubmit}>
        <div>
          <label htmlFor="name">Name:</label>
          <input
            type="text"
            id="name"
            name="name"
            value={formData.name}
            onChange={handleChange}
          />
        </div>
        <div>
          <label htmlFor="password">Password:</label>
          <input
            type="password"
            id="password"
            name="password"
            value={formData.password}
            onChange={handleChange}
          />
        </div>
        <div>
          <label htmlFor="dob">Date of Birth:</label>
          <input
            type="date"
            id="dob"
            name="dob"
            value={formData.dob}
            onChange={handleChange}
          />
        </div>
        <div>
          <label htmlFor="email">Email:</label>
          <input
            type="email"
            id="email"
            name="email"
            value={formData.email}
            onChange={handleChange}
          />
        </div>
        <button type="submit">Register</button>
      </form>
      {/* Display the entered data */}
      <div>
        <h3>Entered Data:</h3>
        <p>Name: {formData.name}</p>
        <p>Password: {formData.password}</p>
        <p>Date of Birth: {formData.dob}</p>
        <p>Email: {formData.email}</p>
      </div>
    </div>
  );
}

export default RegistrationForm;
```


### 20. Carousel in React - with optimization
### 21. form Radio button & checkbox - enable submit button only when both are enabled

To create a React form with a radio button, a checkbox, and a submit button that is only enabled when both the radio button and checkbox are selected, you can use the following example:

```jsx
import React, { useState } from 'react';

function App() {
  const [radioSelected, setRadioSelected] = useState(false);
  const [checkboxSelected, setCheckboxSelected] = useState(false);

  const handleRadioChange = () => {
    setRadioSelected(!radioSelected);
  };

  const handleCheckboxChange = () => {
    setCheckboxSelected(!checkboxSelected);
  };

  return (
    <div>
      <form>
        <label>
          <input
            type="radio"
            name="radioGroup"
            checked={radioSelected}
            onChange={handleRadioChange}
          />
          Radio Button
        </label>

        <label>
          <input
            type="checkbox"
            checked={checkboxSelected}
            onChange={handleCheckboxChange}
          />
          Checkbox
        </label>

        <button type="submit" disabled={!radioSelected || !checkboxSelected}>
          Submit
        </button>
      </form>
    </div>
  );
}

export default App;
```


### 22. Input values should be printed to console using refs

You can create a React component that uses `useRef` to print input values to the console. Here's an example:

```jsx
import React, { useRef } from 'react';

function InputLogger() {
  const inputRef = useRef(null);

  const handlePrintValue = () => {
    console.log('Input Value:', inputRef.current.value);
  };

  return (
    <div>
      <input type="text" ref={inputRef} />
      <button onClick={handlePrintValue}>Print Input Value</button>
    </div>
  );
}

export default InputLogger;
```


### 23. List of items given, create an input field and add button, able to add items to the existing list

```jsx
import React, { useState, useEffect } from "react";

const AddItems = () => {
  const [items, setItems] = useState(["Apple", "Orange", "Mango"]);
  const [newValue, setNewValue] = useState("");
  const addItem = () => {
    setItems([...items, newValue]);
    setNewValue("");
  };
  return (
    <>
      <ul>
        {items.map((item, index) => (
          <li key={index}>{item}</li>
        ))}
      </ul>
      <label htmlFor="addnew">Add new item: </label>
      <input
        type="text"
        placeholder="Enter here"
        id="addnew"
        value={newValue}
        onChange={(e) => {
          setNewValue(e.target.value);
        }}
      ></input>
      <button onClick={addItem}>Add</button>
    </>
  );
};

export default AddItems;

```
### 24. Higher order component 

In React, you can create a higher-order component (HOC) using a functional component by returning a new component that wraps the original component. Here's an example of a simple HOC created with a functional component:

```jsx
import React, { Component } from 'react';

// Higher-Order Component (HOC)
const withCounter = (WrappedComponent) => {
  return function WithCounter(props) {
    const [count, setCount] = useState(0);

    const incrementCount = () => {
      setCount(count + 1);
    };

    return <WrappedComponent count={count} incrementCount={incrementCount} {...props} />;
  };
};

// Component that will be wrapped
const DisplayCounter = ({ count, incrementCount }) => {
  return (
    <div>
      <button onClick={incrementCount}>Increment</button>
      <p>Count: {count}</p>
    </div>
  );
};

// Wrap DisplayCounter with the HOC
const CounterWithHOC = withCounter(DisplayCounter);

function App() {
  return (
    <div>
      <h1>Higher-Order Component Example</h1>
      <CounterWithHOC />
    </div>
  );
}

export default App;
```

### 25. display title and body from API - input field and a filter button, should filter the post title

api -https://jsonplaceholder.typicode.com/posts

```jsx
import React, { useState, useEffect } from 'react';
import axios from 'axios';

function PostList() {
  const [posts, setPosts] = useState([]);
  const [filteredPosts, setFilteredPosts] = useState([]);
  const [filterText, setFilterText] = useState('');

  useEffect(() => {
    // Fetch the data from the API
    axios.get('https://jsonplaceholder.typicode.com/posts')
      .then(response => {
        setPosts(response.data);
        setFilteredPosts(response.data);
      })
      .catch(error => {
        console.error('Error fetching data:', error);
      });
  }, []);

  const handleFilter = () => {
    // Filter the posts based on the input field value
    const filtered = posts.filter(post =>
      post.title.toLowerCase().includes(filterText.toLowerCase())
    );
    setFilteredPosts(filtered);
  };

  return (
    <div>
      <h1>Post List</h1>
      <input
        type="text"
        placeholder="Filter by title"
        value={filterText}
        onChange={(e) => setFilterText(e.target.value)}
      />
      <button onClick={handleFilter}>Filter</button>
      <ul>
        {filteredPosts.map(post => (
          <li key={post.id}>
            <h3>{post.title}</h3>
            <p>{post.body}</p>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default PostList;


```

### 26. Typeahead

```jsx
// src/components/Typeahead.js
import React, { useState, useEffect } from 'react';

function Typeahead() {
  const [products, setProducts] = useState([]);
  const [searchTerm, setSearchTerm] = useState('');
  const [suggestions, setSuggestions] = useState([]);

  useEffect(() => {
    // Fetch products data from the API
    fetch('https://dummyjson.com/data/products?count=10')
      .then((response) => response.json())
      .then((data) => {
        setProducts(data);
      });
  }, []);

  useEffect(() => {
    // Filter products based on the search term
    const filteredProducts = products.filter((product) =>
      product.productName.toLowerCase().includes(searchTerm.toLowerCase())
    );
    setSuggestions(filteredProducts);
  }, [searchTerm, products]);

  return (
    <div>
      <h2>Typeahead Example</h2>
      <input
        type="text"
        placeholder="Search for a product..."
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
      />
      <ul>
        {suggestions.map((product, index) => (
          <li key={index}>{product.productName}</li>
        ))}
      </ul>
    </div>
  );
}

export default Typeahead;



```

### 27. Date picker 

```jsx
import {useState, useEffect} from 'react';

const DatePickerComponent = () => {
  const [fromDate, setFromDate] = useState('');
  const [toDate, setToDate] = useState('');
  const [daysInBetween, setDaysInBetween] = useState('')

  const handleFromDateChange = (e) => {
    setFromDate(e.target.value)
  }

  const handleToDateChange = (e) => {
    setToDate(e.target.value)
  }

  useEffect( () => {
    const diffTime = fromDate && toDate && Math.abs(new Date(toDate) - new Date(fromDate));
    const days = diffTime && Math.ceil(diffTime / (1000 * 60 * 60 * 24));
    setDaysInBetween(days);
  },[fromDate, toDate])

  return(
  <section>
    <h2> Date Picker </h2>
    <div>
      <label htmlFor="fromDate">From Date </label>
      <input type="date" id="fromDate" value={fromDate} onChange={handleFromDateChange}/>
    </div>
    <div>
      <label htmlFor="toDate">To Date </label>
      <input type="date" id="toDate" value={toDate} onChange={handleToDateChange}/>
    </div>
    <h2> Days in between : {daysInBetween} </h2>
  </section>
  )
}

export default DatePickerComponent;
```

### React Form

```jsx
import { useState } from "react";

const LoginForm = () => {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
    dob: "",
    radio1: false,
    radio2: false,
    checkbox: false,
    dropdownValue: "",
    fileUpload: null, // Use null for file input
  });

  const handleChange = (e) => {
    const { name, value, type, checked, files } = e.target;

    // Update state based on the type of input element
    const newValue = type === "checkbox" ? checked : type === "file" ? files[0] : value;

    setFormData({ ...formData, [name]: newValue });
  };

  const handleSubmit = () => {
    console.log(JSON.stringify(formData));
  };

  return (
    <div>
      <h2>Login form</h2>
      <form onSubmit={handleSubmit}>
        <div>
          <label htmlFor="name">Enter name</label>
          <input
            type="text"
            name="name"
            id="name"
            value={formData.name}
            onChange={handleChange}
          />
        </div>
        <div>
          <label htmlFor="email">Enter Email</label>
          <input
            type="email"
            name="email"
            id="email"
            value={formData.email}
            onChange={handleChange}
          />
        </div>
        <div>
          <label htmlFor="password">Enter Password</label>
          <input
            type="password"
            name="password"
            id="password"
            value={formData.password}
            onChange={handleChange}
          />
        </div>
        <div>
          <label htmlFor="dob">Enter DOB</label>
          <input
            type="date"
            name="dob"
            id="dob"
            value={formData.dob}
            onChange={handleChange}
          />
        </div>
        <fieldset>
          <legend>Select Radio</legend>
          <label htmlFor="radio1">Radio 1</label>
          <input
            type="radio"
            name="radio1"
            id="radio1"
            checked={formData.radio1}
            onChange={handleChange}
          />
          <label htmlFor="radio2">Radio 2</label>
          <input
            type="radio"
            name="radio2"
            id="radio2"
            checked={formData.radio2}
            onChange={handleChange}
          />
        </fieldset>
        <div>
          <label htmlFor="checkbox">Select Checkbox</label>
          <input
            type="checkbox"
            name="checkbox"
            id="checkbox"
            checked={formData.checkbox}
            onChange={handleChange}
          />
        </div>
        <div>
          <label htmlFor="dropdown">Select dropdown</label>
          <select
            id="dropdown"
            name="dropdownValue"
            value={formData.dropdownValue}
            onChange={handleChange}
          >
            <option value="option1">Option 1</option>
            <option value="option2">Option 2</option>
            <option value="option3">Option 3</option>
          </select>
        </div>
        <div>
          <label htmlFor="file">File upload</label>
          <input
            type="file"
            id="file"
            name="fileUpload"
            onChange={handleChange}
          />
        </div>
        <button type="submit">Submit Login</button>
      </form>
    </div>
  );
};

export default LoginForm;
```