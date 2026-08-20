# salary-split-bank-details
<!DOCTYPE html>
<html>
<head>
    <title>Salary Split Calculator</title>
    <style>
        body {
            font-family: Arial;
            background: #f2f2f2;
            text-align: center;
            padding: 30px;
        }

        .box {
            background: white;
            padding: 25px;
            width: 350px;
            margin: auto;
            border-radius: 10px;
        }

        input {
            width: 90%;
            padding: 10px;
            margin: 8px;
        }

        button {
            padding: 10px 30px;
            background: green;
            color: white;
            border: none;
            cursor: pointer;
        }
    </style>
</head>

<body>

<div class="box">
    <h2>Salary Split & Bank Details</h2>

    <input type="text" id="name" placeholder="Employee Name">
    <input type="number" id="salary" placeholder="Monthly Salary">
    <input type="text" id="bank" placeholder="Bank Name">
    <input type="text" id="account" placeholder="Account Number">

    <br><br>

    <button onclick="calculate()">Calculate Split</button>

    <h3 id="result"></h3>
</div>

<script>
function calculate() {
    let name = document.getElementById("name").value;
    let salary = document.getElementById("salary").value;
    let bank = document.getElementById("bank").value;
    let account = document.getElementById("account").value;

    let savings = salary * 0.30;
    let expenses = salary * 0.50;
    let remaining = salary * 0.20;

    document.getElementById("result").innerHTML =
        "Name: " + name + "<br>" +
        "Bank: " + bank + "<br>" +
        "Account: " + account + "<br><br>" +
        "Savings (30%): ₹" + savings + "<br>" +
        "Expenses (50%): ₹" + expenses + "<br>" +
        "Remaining (20%): ₹" + remaining;
}
</script>

</body>
</html>
