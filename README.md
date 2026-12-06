# Ex.06 Design of a Standard Calculator
## Date:6/12/2026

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
```
index.html

<!DOCTYPE html>
<html>
<head>
    <title> MyCalculator</title>
    <link rel="stylesheet" href="style.css">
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

body

.calculator
{
    background-color:pink;
}
input
{
    width: 210px;
    height: 40px;
    font-size: 22px;
    text-align: right;
    border-radius: 8px;
    background-color: white;
}
button
{
    width: 45px;
    height: 40px;
    border-radius: 10px;
    background-color: rgb(128, 0, 122);
    color: rgb(255, 255, 255);
    font-size: 16px;
}
button:hover
{
    background-color: pink ;
}

script.js

function press(value) {
    document.getElementById("display").innerHTML += value;
}

function clearDisplay() {
    document.getElementById("display").innerHTML = "0";
}

function calculate() {
    let result = eval(document.getElementById("display").innerHTML);
    document.getElementById("display").innerHTML = result;
}

```

## OUTPUT:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b2150d02-30ea-404b-98e1-6f5f252b4699" />



## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
