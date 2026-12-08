# Ex06 BMI Calculator
## Date: 08-12-2026


## AIM
To develop a responsive and interactive Body Mass Index (BMI) Calculator using React that allows users to input their height and weight, and calculates their BMI to categorize their health status (e.g., Underweight, Normal, Overweight, Obese).

## DESIGN STEPS

### STEP 1: Initialize React Project

<li>Create a new React app using create-react-app.</li>
<li>Install React Router using:</li>
npm install react-router-dom

### STEP 2: Set Up Routing

Create routing structure with react-router-dom:

<li>Home route (/) – Intro or Navigation</li>

<li>BMI Calculator route (/bmi)</li>

<li>Result route (/result)</li>

### STEP 3: Design the BMI Form Page

<li>Create a form to accept Height (in cm or m) and Weight (in kg).</li>

<li>On form submit, navigate to the result page with entered values via URL query params or context/state.</li>

## STEP 4: Handle Input Validation

<li>Check if height and weight are valid numbers.</li>

<li>Optionally, show error messages for invalid inputs.</li>

### STEP 5: Perform BMI Calculation

<li>In the result component:

<li>Extract height and weight from the route (URL or passed state).</li>

<li>Apply the BMI formula:</li>

![image](https://github.com/user-attachments/assets/ec785506-c96b-489e-8783-fb1a5d36101a)
​
 
<li>Convert height from cm to m if needed.</li></li>

### STEP 6: Display Result

<li>Show calculated BMI.</li>

<li>Show category based on BMI range:

<li>Underweight, Normal, Overweight, Obese, etc.</li></li>

### STEP 7: Navigation Options

<li>Provide a button to go back to the BMI form to calculate again.</li>

### STEP 8: Enhancements

<li>Add styling using CSS or Tailwind.</li>

## PROGRAM

## App.css

```css

.container {
  width: 540px;
  margin: 85px auto;
  padding: 25px 35px;
  background-color: white;
  border-radius: 18px;
  box-shadow: 0 5px 18px gray;
  text-align: center;
}

h1 {
  font-size: 36px;
  color: #333;
  margin-bottom: 30px;
}

label {
  display: block;
  text-align: left;
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 10px;
}

input {
  width: 100%;
  padding: 15px;
  margin-bottom: 18px;
  border: 1px solid #aaa;
  border-radius: 6px;
  font-size: 18px;
}

button {
  width: 100%;
  padding: 14px;
  margin-top: 12px;
  background-color: #333;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 18px;
  cursor: pointer;
}

button:hover {
  background-color: #555;
}

.reset {
  background-color: gray;
}

.result {
  background-color: #eee;
  padding: 12px;
  margin-top: 30px;
  border-radius: 12px;
}

.result h2 {
  margin-bottom: 5px;
}

.result p {
  font-size: 20px;
  margin-top: 5px;
}

hr {
  margin-top: 35px;
  border: 0;
  border-top: 1px solid #ddd;
}

.footer {
  font-size: 16px;
  margin-top: 25px;
}

a {
  display: inline-block;
  margin-top: 15px;
  color: #333;
  text-decoration: none;
}

```

## App.jsx

```jsx

import React, { useState } from "react";
import { Routes, Route, Link } from "react-router-dom";
import "./App.css";

function Home() {
  return (
    <div className="container">
      <h1>BMI Calculator</h1>
      <p>Calculate your Body Mass Index</p>
      <Link to="/calculator">
        <button>Start Calculator</button>
      </Link>
    </div>
  );
}

function Calculator() {
  const [height, setHeight] = useState("");
  const [weight, setWeight] = useState("");
  const [bmi, setBmi] = useState(null);
  const [category, setCategory] = useState("");

  const calculateBMI = () => {
    if (!height || !weight || Number(height) <= 0 || Number(weight) <= 0) {
      alert("Please enter valid height and weight");
      return;
    }

    const h = Number(height) / 100;
    const result = Number(weight) / (h * h);

    setBmi(result.toFixed(2));

    if (result < 18.5) {
      setCategory("Underweight");
    } else if (result < 25) {
      setCategory("Normal Weight");
    } else if (result < 30) {
      setCategory("Overweight");
    } else {
      setCategory("Obesity");
    }
  };

  const reset = () => {
    setHeight("");
    setWeight("");
    setBmi(null);
    setCategory("");
  };

  return (
    <div className="container">
      <h1>BMI Calculator</h1>

      <label>Height (cm)</label>
      <input
        type="number"
        value={height}
        onChange={(e) => setHeight(e.target.value)}
        placeholder="Enter height"
      />

      <label>Weight (kg)</label>
      <input
        type="number"
        value={weight}
        onChange={(e) => setWeight(e.target.value)}
        placeholder="Enter weight"
      />

      <button onClick={calculateBMI}>Calculate BMI</button>
      <button className="reset" onClick={reset}>Reset</button>

      {bmi !== null && (
        <div className="result">
          <h2>BMI: {bmi}</h2>
          <p>Category: {category}</p>
        </div>
      )}

      <hr />

      <p className="footer">
        Name: SIRISHA P <br />
        Register Number: 212224040321
      </p>

      <Link to="/">Home</Link>
    </div>
  );
}

function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/calculator" element={<Calculator />} />
    </Routes>
  );
}

export default App;

```

## index.css

```css

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f2f2f2;
}

```

## main.jsx

```jsx

import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App.jsx";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);

```


## OUTPUT

![alt text](image.png)

![alt text](image1.png)
## RESULT
The BMI Calculator successfully takes user input for height and weight, performs the BMI calculation in real-time using React state and event handling, and displays the BMI value along with the corresponding health category.