# Ex.No:06 JavaScript Calculator
## Date:07/12/2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
<!DOCTYPE html>
   <html lang="en">
    <head>
        
        <title> Simple Calculator</title>
    </head>
    <style>
        .calc{
            height:450px;
            width:300px;
            border:solid black;
            border-radius: 20px;
            text-align: center;
            background-color: grey;
        }
        .calculator{
            height:50px;
            width:250px;
            text-align: right;
            font-size: 16px;
            margin-bottom:20px;
            border-radius: 10px;
            

        }
        .row{
            display:flux;
            justify-content: center;
        }
        input[type="button"]
        {
            height:45px;
            width:45px;
            border:solid black;
            font-size: 17px;
            margin: 10px;

        }
        input[value="c"]{
            background-color:red;
            color:white;

        }
        input[value="="]{
            background-color: green;
            color:white;
        }
       
        .calc{
            margin-top: 100px;
            margin-bottom: auto;
            margin-left: auto;
            margin-right: auto;
        }

    </style>
    </head>
    <body>
        <div class="calc">
            <h1>Simple Calculator</h1>
            <input type="text" id="cal" class="calculator">
            <div class="row">
                <input type="button" value="1" onclick="cal.value+='1'">
                <input type="button" value="2" onclick="cal.value+='2'">
                <input type="button" value="3" onclick="cal.value+='3'">
                <input type="button" value="+" onclick="cal.value+='+'">
            </div>
            <div class="row">
                <input type="button" value="4" onclick="cal.value+='4'">
                <input type="button" value="5" onclick="cal.value+='5'">
                <input type="button" value="6" onclick="cal.value+='6'">
                <input type="button" value="-" onclick="cal.value+='-'">
            </div>
            <div class="row">
                <input type="button" value="7" onclick="cal.value+='7'">
                <input type="button" value="8" onclick="cal.value+='8'">
                <input type="button" value="9" onclick="cal.value+='9'">
                <input type="button" value="*" onclick="cal.value+='*'">
            </div>
            <div class="row">
                <input type="button" value="0" onclick="cal.value+='0'">
                <input type="button" value="=" onclick="cal.value=eval(cal.value)">
                <input type="button" value="c" onclick="cal.value=''">
                <input type="button" value="/" onclick="cal.value+='/'">
            </div>
        </div>
    </body>

   </html> 


## OUTPUT
<img width="1848" height="971" alt="image" src="https://github.com/user-attachments/assets/dab3e63f-b469-4779-a198-ffaabee8ddc0" />

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


