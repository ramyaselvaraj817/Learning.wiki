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