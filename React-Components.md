1. [Tic-Tac-Toe](https://github.com/ramyaselvaraj817/Learning/wiki/Tic-Tac-Toe)
## 1. Login

```jsx

import { useState } from "react";

const Login = () => {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [isLoading, setIsLoading] = useState(false);
  const [errors, setErrors] = useState({ email: "", password: "", failed: "" });
  const [success, setSuccess] = useState(false);
  const [response, setResponse] = useState([]);

  const disabledButton =
    isLoading || errors.email || errors.password || errors.failed;
  const handleInputChange = (e) => {
    setErrors({ email: "", password: "" });
    const { name, value } = e.target;
    if (name === "email") {
      setEmail(value);
    } else if (name === "password") {
      setPassword(value);
    }
  };

  const handleLogin = async () => {
    const emailRegex = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;

    if (!emailRegex.test(email)) {
      debugger;
      setErrors((prevState) => ({
        ...prevState,
        email: "Please enter Valid Email Address",
      }));
      return;
    }
    if (password.length < 6) {
      setErrors((prevState) => ({
        ...prevState,
        password: "Please enter password of length > 6",
      }));
      return;
    }

    postLogin();
  };

  const postLogin = async () => {
    setIsLoading(true);
    try {
      const response = await fetch("https://dummyjson.com/auth/login", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          username: "kminchelle",
          password: "0lelplR",
        }),
      });

      response.then(() => {
        if (response.ok) {
          const res = response.json();
          setSuccess(true);
          debugger;
          setResponse(res);
          setError({ email: "", password: "", failed: "" });
        } else {
          setError((prevState) => ({ ...prevState, failed: "Login failed" }));
        }
      });
    } catch (e) {
      setErrors((prevState) => ({
        ...prevState,
        failed: "Login failed, check your credentials",
      }));
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <section>
      <h2>User Login</h2>
      <div>
        <label htmlFor="name">Email : </label>
        <input
          type="email"
          name="email"
          value={email}
          onChange={handleInputChange}
          placeholder="Enter Email"
        />
      </div>
      <div>
        <label htmlFor="password">Password: </label>
        <input
          type="password"
          name="password"
          value={password}
          onChange={handleInputChange}
          placeholder="Enter Password"
        />
      </div>
      {errors.email && <p>{errors.email}</p>}
      {errors.password && <p>{errors.password}</p>}
      {errors.failed && <p>{errors.failed}</p>}
      <div>
        <button disabled={disabledButton} onClick={handleLogin}>
          Submit
        </button>
      </div>
      {response && response.map((item) => <p>{item.firstName}</p>)}
      {success && <p>Success Message</p>}
    </section>
  );
};

export default Login;


```

## 2. Grocery

```jsx

import { useState, useEffect } from "react";
import "./Grocery.css";

const Grocery = () => {
  const [input, setInput] = useState(0);
  const [linesArray, setLinesArray] = useState([
    [2, 3, 4],
    [1, 4, 5],
    [3],
    [4],
    [2],
  ]);

  const handleInputChange = (e) => {
    setInput(e.target.value);
  };
  const handleCheckout = () => {
    let leastAmount = Number.MAX_SAFE_INTEGER;
    let leastItemArray;
    debugger;
    for (let line of linesArray) {
      let sum = line.reduce((acc, curr) => acc + curr);
      if (sum < leastAmount) {
        leastAmount = sum;
        leastItemArray = line;
      }
    }
    leastItemArray.push(input);
    setInput(0);
  };

  useEffect(() => {
    const timer = setInterval(() => {
      setLinesArray((prevState) => {
        return prevState.map((line) => {
          return [line[0] > 0 ? line[0] - 1 : line.slice(2), ...line.slice(1)];
        });
      });
    }, 1000);

    return () => {
      clearTimeout(timer);
    };
  }, []);
  return (
    <section>
      <h2>Grocery Checkout Page</h2>
      <div>
        <label htmlFor="groceryInput">Enter Items</label>
        <input
          type="number"
          id="groceryInput"
          value={input}
          onChange={handleInputChange}
        />
      </div>
      <div className="lines__array">
        {linesArray.map((line) => (
          <div>
            {line.map((item) => (
              <div>{item}</div>
            ))}
          </div>
        ))}
      </div>
      <button onClick={handleCheckout}>Submit</button>
    </section>
  );
};

export default Grocery;




```

## 3. Star Component

```jsx
import { useState } from "react";
import "./Star.css";

const StarRating = () => {
  const [rating, setRating] = useState(2);

  const handleRateChange = (i) => {
    setRating(i);
  };

  const renderRating = () => {
    let starsArray = [];
    for (let i = 1; i <= 5; i++) {
      let starClass = i <= rating ? "filled" : "empty";
      starsArray.push(
        <span
          className={starClass}
          index={i}
          onClick={() => handleRateChange(i)}
        >
          ✰
        </span>
      );
    }
    return starsArray;
  };

  return (
    <section>
      <h2>Star Rating Component</h2>
      <div>{renderRating()}</div>
    </section>
  );
};

export default StarRating;

CSS

.filled {
  font-size: 24px;
  color: orange;
  cursor: pointer;
}

.empty {
  font-size: 24px;
  color: grey;
  cursor: pointer;
}


```

## 4. Context Menu

```jsx
import React, { useState } from 'react';

const ContextMenu = ({ isVisible, top, left, items, onClose }) => {
  if (!isVisible) {
    return null;
  }

  const menuStyle = {
    position: 'fixed',
    top: `${top}px`,
    left: `${left}px`,
    backgroundColor: 'white',
    border: '1px solid #ccc',
    boxShadow: '0px 0px 5px rgba(0, 0, 0, 0.2)',
    zIndex: 1000,
  };

  const handleItemClick = (item) => {
    onClose();
    item.action(); // Execute the action associated with the clicked item
  };

  return (
    <div style={menuStyle}>
      <ul>
        {items.map((item, index) => (
          <li key={index} onClick={() => handleItemClick(item)}>
            {item.label}
          </li>
        ))}
      </ul>
    </div>
  );
};

const App = () => {
  const [contextMenu, setContextMenu] = useState({
    isVisible: false,
    top: 0,
    left: 0,
    items: [],
  });

  const handleContextMenu = (event) => {
    event.preventDefault();

    setContextMenu({
      isVisible: true,
      top: event.clientY,
      left: event.clientX,
      items: [
        { label: 'Option 1', action: () => alert('Option 1 clicked') },
        { label: 'Option 2', action: () => alert('Option 2 clicked') },
      ],
    });
  };

  const closeContextMenu = () => {
    setContextMenu({ isVisible: false });
  };

  return (
    <div onContextMenu={handleContextMenu}>
      <h1>Right-click me for context menu</h1>
      <ContextMenu {...contextMenu} onClose={closeContextMenu} />
    </div>
  );
};

export default App;



```

## 5. PopOver

```jsx

import { useState } from "react";

const popOverWrapper = {
  position: "relative",
  display: "inline-block",
};

const triggerContent = {
  cursor: "pointer",
};

const PopOverChild = ({ content, children, position }) => {
  const calculatePopoverStyles = (position) => {
    const baseStyles = {
      position: "absolute",
      backgroundColor: "#fff",
      border: "1px solid #ccc",
      boxShadow: "0 2px 4px rgba(0, 0, 0, 0.2)",
      padding: "10px",
      zIndex: 100,
      display: "block",
      minWidth: "200px",
      maxWidth: "300px",
      borderRadius: "4px",
      color: "#333",
      fontSize: "14px",
    };

    switch (position) {
      case "bottom":
        return {
          ...baseStyles,
          top: "100%",
        };
      case "top":
        return {
          ...baseStyles,
          bottom: "100%",
        };
      case "right":
        return {
          ...baseStyles,
          left: "100%",
        };
      case "left":
        return {
          ...baseStyles,
          right: "100%",
        };
      default:
        return baseStyles;
    }
  };

  const [showpopover, setShowpopover] = useState(false);

  const togglePopOver = () => {
    setShowpopover(!showpopover);
  };

  return (
    <div style={popOverWrapper}>
      <div style={triggerContent} onClick={togglePopOver}>
        {children}
      </div>
      {showpopover && (
        <div style={calculatePopoverStyles(position)}>{content}</div>
      )}
    </div>
  );
};

export default PopOverChild;


<PopOverChild content="Hello this is a popover" position="top">
        <button>Click PopOver</button>
</PopOverChild>


```

## 6. Accordion 

```jsx

import React, { useState } from 'react';
import './Accordion.css'; // Import your CSS file

const Accordion = ({ items }) => {
  const [activeIndex, setActiveIndex] = useState(null);

  const onTitleClick = (index) => {
    setActiveIndex(index === activeIndex ? null : index);
  };

  return (
    <div className="accordion">
      {items.map((item, index) => (
        <div className="accordion-item" key={index}>
          <div
            className={`accordion-title ${activeIndex === index ? 'active' : ''}`}
            onClick={() => onTitleClick(index)}
          >
            {item.title}
          </div>
          {activeIndex === index && (
            <div className="accordion-content">{item.content}</div>
          )}
        </div>
      )}
    </div>
  );
};

export default Accordion;


import React from 'react';
import Accordion from './Accordion';

const items = [
  {
    title: 'Section 1',
    content: 'Content for section 1 goes here.',
  },
  {
    title: 'Section 2',
    content: 'Content for section 2 goes here.',
  },
  // Add more sections as needed
];

function App() {
  return (
    <div>
      <h1>Accordion Example</h1>
      <Accordion items={items} />
    </div>
  );
}

export default App;



/* Add your custom styles for the Accordion component here */

.accordion {
  width: 100%;
}

.accordion-item {
  border: 1px solid #ccc;
  margin-bottom: 10px;
}

.accordion-title {
  cursor: pointer;
  background-color: #f0f0f0;
  padding: 10px;
}

.accordion-title.active {
  background-color: #e0e0e0;
}

.accordion-content {
  padding: 10px;
}



```
## 7. Image Carousel

```jsx

import React, { useState } from 'react';
import './ImageCarousel.css'; // Import your CSS file

const ImageCarousel = ({ images }) => {
  const [currentImageIndex, setCurrentImageIndex] = useState(0);

  const nextImage = () => {
    setCurrentImageIndex((currentImageIndex + 1) % images.length);
  };

  const prevImage = () => {
    setCurrentImageIndex(
      currentImageIndex === 0 ? images.length - 1 : currentImageIndex - 1
    );
  };

  return (
    <div className="image-carousel">
      <button className="carousel-button" onClick={prevImage}>
        &lt;
      </button>
      <img
        src={images[currentImageIndex]}
        alt={`Image ${currentImageIndex + 1}`}
        className="carousel-image"
      />
      <button className="carousel-button" onClick={nextImage}>
        &gt;
      </button>
    </div>
  );
};

export default ImageCarousel;


import React from 'react';
import ImageCarousel from './ImageCarousel';

const images = [
  'image1.jpg',
  'image2.jpg',
  'image3.jpg',
  // Add more image URLs as needed
];

function App() {
  return (
    <div>
      <h1>Image Carousel Example</h1>
      <ImageCarousel images={images} />
    </div>
  );
}

export default App;


/* Add your custom styles for the ImageCarousel component here */

.image-carousel {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
}

.carousel-button {
  font-size: 24px;
  background: transparent;
  border: none;
  cursor: pointer;
  outline: none;
  padding: 10px;
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
}

.carousel-image {
  max-width: 100%;
  max-height: 300px; /* Adjust the height as needed */
  object-fit: cover;
}



```