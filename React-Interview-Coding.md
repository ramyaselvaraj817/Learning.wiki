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