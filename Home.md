Welcome to the calcometre <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Scientific Calculator</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        .calculator {
            background: #333;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            width: 400px;
        }

        .display {
            background: #000;
            color: #fff;
            font-size: 1.8em;
            padding: 15px;
            text-align: right;
            margin-bottom: 15px;
            border-radius: 8px;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: flex-end;
            overflow: hidden;
            word-break: break-all;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            gap: 8px;
        }

        button {
            padding: 15px 10px;
            font-size: 1em;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
            font-weight: bold;
            min-height: 50px;
        }

        .number, .decimal {
            background: #666;
            color: white;
        }

        .operator {
            background: #ff9500;
            color: white;
        }

        .advanced {
            background: #4a90e2;
            color: white;
            font-size: 0.9em;
        }

        .clear {
            background: #a6a6a6;
            color: black;
        }

        .equals {
            background: #ff9500;
            color: white;
            grid-column: span 2;
        }

        .zero {
            grid-column: span 2;
        }

        button:hover {
            opacity: 0.8;
            transform: scale(0.95);
        }

        button:active {
            transform: scale(0.9);
        }

        .function {
            background: #28a745;
            color: white;
            font-size: 0.85em;
        }

        .constant {
            background: #6f42c1;
            color: white;
            font-size: 0.9em;
        }
    </style>
</head>
<body>
    <div class="calculator">
        <div class="display" id="display">0</div>
        <div class="buttons">
            <!-- Row 1: Advanced Functions -->
            <button class="function" onclick="applyFunction('sin')">sin</button>
            <button class="function" onclick="applyFunction('cos')">cos</button>
            <button class="function" onclick="applyFunction('tan')">tan</button>
            <button class="function" onclick="applyFunction('log')">log</button>
            <button class="function" onclick="applyFunction('ln')">ln</button>
            <button class="constant" onclick="insertConstant('π')">π</button>
            
            <!-- Row 2: Powers and Roots -->
            <button class="advanced" onclick="applyFunction('square')">x²</button>
            <button class="advanced" onclick="applyFunction('cube')">x³</button>
            <button class="advanced" onclick="appendOperator('^')">x^y</button>
            <button class="advanced" onclick="applyFunction('sqrt')">√x</button>
            <button class="advanced" onclick="applyFunction('cbrt')">∛x</button>
            <button class="advanced" onclick="applyFunction('reciprocal')">1/x</button>
            
            <!-- Row 3: Basic Operations -->
            <button class="clear" onclick="clearAll()">C</button>
            <button class="clear" onclick="clearEntry()">CE</button>
            <button class="clear" onclick="deleteLast()">⌫</button>
            <button class="operator" onclick="appendOperator('/')">/</button>
            <button class="constant" onclick="insertConstant('e')">e</button>
            <button class="advanced" onclick="applyFunction('factorial')">x!</button>
            
            <!-- Row 4: Numbers and Operations -->
            <button class="number" onclick="appendNumber('7')">7</button>
            <button class="number" onclick="appendNumber('8')">8</button>
            <button class="number" onclick="appendNumber('9')">9</button>
            <button class="operator" onclick="appendOperator('*')">×</button>
            <button class="advanced" onclick="applyFunction('percent')">%</button>
            <button class="advanced" onclick="appendOperator('mod')">mod</button>
            
            <!-- Row 5: Numbers and Operations -->
            <button class="number" onclick="appendNumber('4')">4</button>
            <button class="number" onclick="appendNumber('5')">5</button>
            <button class="number" onclick="appendNumber('6')">6</button>
            <button class="operator" onclick="appendOperator('-')">-</button>
            <button class="advanced" onclick="toggleSign()">+/-</button>
            <button class="advanced" onclick="applyFunction('abs')">|x|</button>
            
            <!-- Row 6: Numbers and Operations -->
            <button class="number" onclick="appendNumber('1')">1</button>
            <button class="number" onclick="appendNumber('2')">2</button>
            <button class="number" onclick="appendNumber('3')">3</button>
            <button class="operator" onclick="appendOperator('+')">+</button>
            <button class="advanced" onclick="openParenthesis()">(</button>
            <button class="advanced" onclick="closeParenthesis()">)</button>
            
            <!-- Row 7: Bottom Row -->
            <button class="number zero" onclick="appendNumber('0')">0</button>
            <button class="decimal" onclick="appendDecimal()">.</button>
            <button class="equals" onclick="calculate()">=</button>
        </div>
    </div>

    <script>
        let display = document.getElementById('display');
        let currentInput = '0';
        let operator = '';
        let previousInput = '';
        let shouldResetDisplay = false;
        let expression = '';

        function updateDisplay() {
            display.textContent = currentInput;
        }

        function appendNumber(number) {
            if (shouldResetDisplay) {
                currentInput = '0';
                shouldResetDisplay = false;
            }
            
            if (currentInput === '0') {
                currentInput = number;
            } else {
                currentInput += number;
            }
            updateDisplay();
        }

        function appendDecimal() {
            if (shouldResetDisplay) {
                currentInput = '0';
                shouldResetDisplay = false;
            }
            
            if (!currentInput.includes('.')) {
                currentInput += '.';
                updateDisplay();
            }
        }

        function appendOperator(op) {
            if (operator && !shouldResetDisplay) {
                calculate();
            }
            
            previousInput = currentInput;
            operator = op;
            shouldResetDisplay = true;
        }

        function calculate() {
            if (!operator || shouldResetDisplay) return;
            
            let prev = parseFloat(previousInput);
            let current = parseFloat(currentInput);
            let result;
            
            switch (operator) {
                case '+':
                    result = prev + current;
                    break;
                case '-':
                    result = prev - current;
                    break;
                case '*':
                    result = prev * current;
                    break;
                case '/':
                    if (current === 0) {
                        currentInput = 'Error';
                        updateDisplay();
                        resetCalculator();
                        return;
                    }
                    result = prev / current;
                    break;
                case '^':
                    result = Math.pow(prev, current);
                    break;
                case 'mod':
                    result = prev % current;
                    break;
                default:
                    return;
            }
            
            result = Math.round(result * 1000000000) / 1000000000;
            currentInput = result.toString();
            updateDisplay();
            operator = '';
            previousInput = '';
            shouldResetDisplay = true;
        }

        function applyFunction(func) {
            let value = parseFloat(currentInput);
            let result;
            
            switch (func) {
                case 'square':
                    result = Math.pow(value, 2);
                    break;
                case 'cube':
                    result = Math.pow(value, 3);
                    break;
                case 'sqrt':
                    if (value < 0) {
                        currentInput = 'Error';
                        updateDisplay();
                        shouldResetDisplay = true;
                        return;
                    }
                    result = Math.sqrt(value);
                    break;
                case 'cbrt':
                    result = Math.cbrt(value);
                    break;
                case 'reciprocal':
                    if (value === 0) {
                        currentInput = 'Error';
                        updateDisplay();
                        shouldResetDisplay = true;
                        return;
                    }
                    result = 1 / value;
                    break;
                case 'sin':
                    result = Math.sin(value * Math.PI / 180); // Convert to radians
                    break;
                case 'cos':
                    result = Math.cos(value * Math.PI / 180);
                    break;
                case 'tan':
                    result = Math.tan(value * Math.PI / 180);
                    break;
                case 'log':
                    if (value <= 0) {
                        currentInput = 'Error';
                        updateDisplay();
                        shouldResetDisplay = true;
                        return;
                    }
                    result = Math.log10(value);
                    break;
                case 'ln':
                    if (value <= 0) {
                        currentInput = 'Error';
                        updateDisplay();
                        shouldResetDisplay = true;
                        return;
                    }
                    result = Math.log(value);
                    break;
                case 'factorial':
                    if (value < 0 || value % 1 !== 0 || value > 170) {
                        currentInput = 'Error';
                        updateDisplay();
                        shouldResetDisplay = true;
                        return;
                    }
                    result = factorial(value);
                    break;
                case 'percent':
                    result = value / 100;
                    break;
                case 'abs':
                    result = Math.abs(value);
                    break;
                default:
                    return;
            }
            
            result = Math.round(result * 1000000000) / 1000000000;
            currentInput = result.toString();
            updateDisplay();
            shouldResetDisplay = true;
        }

        function factorial(n) {
            if (n === 0 || n === 1) return 1;
            let result = 1;
            for (let i = 2; i <= n; i++) {
                result *= i;
            }
            return result;
        }

        function insertConstant(constant) {
            if (shouldResetDisplay) {
                currentInput = '0';
                shouldResetDisplay = false;
            }
            
            if (currentInput === '0') {
                currentInput = '';
            }
            
            switch (constant) {
                case 'π':
                    currentInput = Math.PI.toString();
                    break;
                case 'e':
                    currentInput = Math.E.toString();
                    break;
            }
            updateDisplay();
        }

        function toggleSign() {
            if (currentInput !== '0') {
                if (currentInput.startsWith('-')) {
                    currentInput = currentInput.substring(1);
                } else {
                    currentInput = '-' + currentInput;
                }
                updateDisplay();
            }
        }

        function clearAll() {
            currentInput = '0';
            operator = '';
            previousInput = '';
            shouldResetDisplay = false;
            updateDisplay();
        }

        function clearEntry() {
            currentInput = '0';
            updateDisplay();
        }

        function deleteLast() {
            if (currentInput.length > 1) {
                currentInput = currentInput.slice(0, -1);
            } else {
                currentInput = '0';
            }
            updateDisplay();
        }

        function resetCalculator() {
            operator = '';
            previousInput = '';
            shouldResetDisplay = true;
        }

        // Enhanced keyboard support
        document.addEventListener('keydown', function(event) {
            event.preventDefault();
            
            if (event.key >= '0' && event.key <= '9') {
                appendNumber(event.key);
            } else if (event.key === '.') {
                appendDecimal();
            } else if (event.key === '+') {
                appendOperator('+');
            } else if (event.key === '-') {
                appendOperator('-');
            } else if (event.key === '*') {
                appendOperator('*');
            } else if (event.key === '/') {
                appendOperator('/');
            } else if (event.key === '^') {
                appendOperator('^');
            } else if (event.key === 'Enter' || event.key === '=') {
                calculate();
            } else if (event.key === 'Escape' || event.key === 'c' || event.key === 'C') {
                clearAll();
            } else if (event.key === 'Backspace') {
                deleteLast();
            } else if (event.key === 's') {
                applyFunction('sqrt');
            } else if (event.key === 'q') {
                applyFunction('square');
            }
        });
    </script>
</body>
</html>
wiki!
