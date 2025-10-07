# INCDEC-OPERATOR
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Counter App</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0b0f1a;
      color: #e0e0e0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .counter-container {
      text-align: center;
      background: #111827;
      padding: 40px;
      border-radius: 12px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.5);
    }
    h1 {
      font-size: 3rem;
      margin-bottom: 20px;
      color: #00ffd5;
    }
    button {
      padding: 10px 20px;
      margin: 5px;
      font-size: 1rem;
      font-weight: bold;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      transition: 0.3s;
    }
    .increase { background: #00ffd5; color: #0b0f1a; }
    .increase:hover { background: #00c3a6; }
    .decrease { background: crimson; color: white; }
    .decrease:hover { background: darkred; }
    .reset { background: orange; color: black; }
    .reset:hover { background: darkorange; }
  </style>
</head>
<body>
  <div class="counter-container">
    <h1 id="count">0</h1>
    <button class="increase" onclick="increase()">Add</button>
    <button class="decrease" onclick="decrease()">Decrease</button>
    <button class="reset" onclick="resetCounter()">Reset</button>
  </div>

  <script>
    let count = 0;
    const countDisplay = document.getElementById("count");

    function increase() {
      count++;
      countDisplay.innerText = count;
    }

    function decrease() {
      count--;
      countDisplay.innerText = count;
    }

    function resetCounter() {
      count = 0;
      countDisplay.innerText = count;
    }
  </script>
</body>
</html>
