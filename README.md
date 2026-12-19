# Ex.06 Design of a Standard Calculator
## Date:11/11/2026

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

<!DOCTYPE html>
<html>
<head>
    <title>Modern Calculator</title>

    <style>
        body {
            font-family: Arial;
            background: linear-gradient(135deg, #667eea, #764ba2);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .calculator {
            background: #1e1e2f;
            padding: 25px;
            border-radius: 20px;
            width: 300px;
            box-shadow: 0 10px 30px #222;
        }

        h2 {
            color: white;
            text-align: center;
        }

        #display {
            width: 100%;
            height: 60px;
            box-sizing: border-box;
            font-size: 28px;
            text-align: right;
            padding: 10px;
            margin-bottom: 15px;
            border: none;
            border-radius: 10px;
            background: #eee;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        button {
            padding: 18px;
            font-size: 20px;
            border: none;
            border-radius: 10px;
            background: #34344a;
            color: white;
            cursor: pointer;
        }

        button:hover {
            background: #5555aa;
        }

        .operator {
            background: #764ba2;
        }

        .clear {
            background: #e74c3c;
        }

        .equal {
            background: #00b894;
            grid-column: span 2;
        }
    </style>
</head>

<body>

<div class="calculator">

    <h2>Modern Calculator</h2>

    <input type="text" id="display" readonly>

    <div class="buttons">

        <button class="clear" onclick="clearDisplay()">C</button>
        <button class="operator" onclick="addValue('%')">%</button>
        <button class="operator" onclick="addValue('/')">/</button>
        <button class="operator" onclick="addValue('*')">*</button>

        <button onclick="addValue('7')">7</button>
        <button onclick="addValue('8')">8</button>
        <button onclick="addValue('9')">9</button>
        <button class="operator" onclick="addValue('-')">-</button>

        <button onclick="addValue('4')">4</button>
        <button onclick="addValue('5')">5</button>
        <button onclick="addValue('6')">6</button>
        <button class="operator" onclick="addValue('+')">+</button>

        <button onclick="addValue('1')">1</button>
        <button onclick="addValue('2')">2</button>
        <button onclick="addValue('3')">3</button>
        <button onclick="addValue('.')">.</button>

        <button onclick="addValue('0')">0</button>
        <button class="equal" onclick="calculate()">=</button>

    </div>
</div>

<script>

function addValue(value) {
    document.getElementById("display").value += value;
}

function clearDisplay() {
    document.getElementById("display").value = "";
}

function calculate() {
    let expression = document.getElementById("display").value;

    try {
        if (!/^[0-9+\-*/%.() ]+$/.test(expression)) {
            throw new Error();
        }

        let result = Function('"use strict"; return (' + expression + ')')();

        document.getElementById("display").value =
            Number.isFinite(result) ? result : "Error";

    } catch {
        document.getElementById("display").value = "Error";
    }
}

</script>

</body>
</html>

## OUTPUT:
<img width="656" height="727" alt="Screenshot 2026-12-19 135317" src="https://github.com/user-attachments/assets/135be6e6-633d-44e4-a8dd-2986f9017aca" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
