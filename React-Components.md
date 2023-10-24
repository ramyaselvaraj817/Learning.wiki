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