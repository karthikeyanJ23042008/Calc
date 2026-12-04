# Ex.06 Design of a Standard Calculator
## Date:04/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
index.html

<!DOCTYPE html>
<html>
<head>
    <title> MyCalculator</title>
    <link rel="stylesheet" href="style.css"
</head>

<body>
<div class="calculator">
    <h1> My Calculator</h1>
    <div id="display">
        0
    </div>

<br>

<button onclick="press('7')">7</button>
<button onclick="press('8')">8</button>
<button onclick="press('9')">9</button>
<button onclick="press('/')">/</button>
<br>
<button onclick="press('4')">4</button>
<button onclick="press('5')">5</button>
<button onclick="press('6')">6</button>
<button onclick="press('*')">*</button>
<br>
<button onclick="press('1')">1</button>
<button onclick="press('2')">2</button>
<button onclick="press('3')">3</button>
<button onclick="press('-')">-</button>
<br>
<button onclick="clearDisplay()">C</button>
<button onclick="press('0')">0</button>
<button onclick="press('.')">.</button>
<button onclick="press('+')">+</button>
<br>
<button onclick="calculate()">=</button>
</div>
<script src="script.js"></script>
</body>
</html>

style.css

body {
    background-color: #dceeff;
    text-align: center;
    font-family: Arial;
}

.calculator {
    background-color: #243447;
    width: 280px;
    padding: 20px;
    border-radius: 12px;
    margin: 50px auto;
}

#display {
    background-color: white;
    color: black;
    padding: 15px;
    margin-bottom: 15px;
    text-align: right;
    font-size: 25px;
    border-radius: 5px;
}

button {
    width: 55px;
    height: 45px;
    margin: 4px;
    border: none;
    border-radius: 6px;
    background-color: #e6e6e6;
    font-size: 18px;
}

button:hover {
    background-color: #a8d8ff;
}

script.js


let display = document.getElementById("display");

function press(value) {
    if (display.innerHTML === "0" &&
        !["+", "-", "*", "/", "."].includes(value)) {
        display.innerHTML = value;
    }
    else {
        display.innerHTML += value;
    }
}


function clearDisplay() {
    display.innerHTML = "0";
}

function calculate() {
    try {
        display.innerHTML = eval(display.innerHTML);
    } catch {
        display.innerHTML = "Error";
    }
}


## OUTPUT:

<img width="1920" height="1080" alt="Screenshot (94)" src="https://github.com/user-attachments/assets/9f528595-25b4-46cb-9510-9a296a4d3f97" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
