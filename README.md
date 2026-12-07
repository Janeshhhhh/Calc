# Ex.06 Design of a Standard Calculator
## Date: 07-12-2026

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
calc_java.html
```
<html>
<head>
    <title>Calculator</title>
    <link rel="stylesheet" href="calculator.css">
</head>

<body>
    <header>
        <h2>CALCULATOR</h2>
    </header>

    <script>
        function Numbers(x) {
        document.getElementById('display').value += x;
            }

        function Operator(y) {
        document.getElementById('display').value += y;
            }

        function AC() {
        document.getElementById('display').value = '';
            }

        function result() {
        var expr = document.getElementById('display').value;
        document.getElementById('display').value = eval(expr);
            }
    </script>

    <div class="full-calculator">
        <div class="calculator">
            <input type="text" id="display" readonly>

        <div class="buttons">

        <button class="clear" onclick="AC()">C</button>
        <button class="clear" onclick="AC()">DEL</button>
        <button class="operator" onclick="Operator('%')">%</button>
        <button class="operator" onclick="Operator('/')">&divide;</button>

        <button onclick="Numbers('7')">7</button>
        <button onclick="Numbers('8')">8</button>
        <button onclick="Numbers('9')">9</button>
        <button class="operator" onclick="Operator('*')">&times;</button>

        <button onclick="Numbers('4')">4</button>
        <button onclick="Numbers('5')">5</button>
        <button onclick="Numbers('6')">6</button>
        <button class="operator" onclick="Operator('+')">+</button>

        <button onclick="Numbers('1')">1</button>
        <button onclick="Numbers('2')">2</button>
        <button onclick="Numbers('3')">3</button>
        <button class="operator" onclick="Operator('-')">&minus;</button>

        <button onclick="Numbers('.')">.</button>
        <button onclick="Numbers('0')">0</button>
        <button onclick="Numbers('00')">00</button>
        <button class="equal" onclick="result()">=</button>

        </div>

        </div>
    </div>

    <footer>
        <h3>&copy; Janesh M (26017589)</h3>
    </footer>

</body>
</html>
```
<br>

calculator.css
```
body {
    margin: 0;
    display: flex;
    flex-direction: column;
    font-family: Arial;
    background-color: oldlace;
}

header {
    background-color: rgb(60, 79, 45);
    color: oldlace;
    text-align: center;
    padding: 5px;
}

.full-calculator {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 30px;
}

.calculator {
    background-color: oldlace;
    border: 5px solid rgb(116, 132, 91);
    border-radius: 55px;
    padding: 15px;
    width: 319px;
}

#display {
    width: 100%;
    height: 90px;
    font-size: 30px;
    text-align: right;
    padding: 12px;
    border: 4px solid rgb(116, 132, 91);
    border-radius: 45px;
    background-color: lightcyan;
    margin-bottom: 15px;
}

.buttons {
    text-align: center;
}

button {
    display: inline-block;
    width: 65px;
    height: 60px;
    margin: 4px;
    font-size: 26px;
    border-radius: 40px;
    background-color: rgb(60, 79, 45);
    color: white;
}

button:hover {
    color: black;
}

.operator {
    background-color: goldenrod;
    color: white;
}

.clear {
    background-color: red;
    width: 70px;
    height: 68px;
}

.equal {
    background-color: rgb(54, 106, 15);
}

footer {
    background-color: rgb(60, 79, 45);
    color: oldlace;
    text-align: center;
    padding: 6.5px;
}
```

## OUTPUT:
![alt text](image.png)
<br>
Server Side:
![alt text](image-1.png)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
