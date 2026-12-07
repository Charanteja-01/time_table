# Ex04 Time Table
# Date:
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Saveetha Slot Time Table</title>

  <style>
    body {
      background: white;
      font-family: "Times New Roman", serif;
      padding: 25px;
    }

    .container {
      max-width: 1500px;
      margin: 0;
    }

    h3 {
      margin: 0 0 25px;
      font-size: 19px;
    }

    table {
      border-collapse: collapse;
      text-align: left;
      margin-bottom: 28px;
    }

    .timetable {
      width: 100%;
      table-layout: fixed;
    }

    th, td {
      border: 1px solid #999;
      padding: 9px 10px;
      font-size: 16px;
    }

    .timetable th {
      background: #ddd;
      text-align: center;
    }

    .timetable th:first-child,
    .timetable td:first-child {
      background: #b45bd1;
      font-weight: bold;
      width: 125px;
    }

    .timetable td {
      background: #f3f1df;
    }

    .subjects {
      width: 82%;
    }

    .subjects th {
      background: #28a4cf;
      text-align: center;
    }

    .subjects td {
      background: #f3f1df;
    }

    @media (max-width: 900px) {
      body {
        padding: 10px;
      }

      .table-wrap {
        overflow-x: auto;
      }

      .timetable {
        min-width: 1250px;
      }
    }
  </style>
</head>

<body>

<div class="container">

  <h3>SLOT TIME TABLE</h3>

  <!-- WEEKLY SLOT TIME TABLE -->

  <div class="table-wrap">

    <table class="timetable">

      <tr>
        <th>DAY/TIME</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
        <th>Saturday</th>
      </tr>

      <tr>
        <td>8:00–9:29</td>
        <td>INTRO TO ML</td>
        <td>INTRO TO ML</td>
        <td>INTRO TO ML</td>
        <td>FREE SLOT</td>
        <td>INTRO TO ML</td>
        <td>FWAD</td>
      </tr>

      <tr>
        <td>9:30–9:44</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
      </tr>

      <tr>
        <td>9:45–11:14</td>
        <td>FWAD</td>
        <td>FWAD</td>
        <td>PMP</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>BASIC FINANCIAL ACCOUNTING</td>
      </tr>

      <tr>
        <td>11:15–11:29</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
      </tr>

      <tr>
        <td>11:30–12:14</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>MENTOR MEET</td>
        <td>FREE SLOT</td>
      </tr>

      <tr>
        <td>12:15–12:59</td>
        <td>FREE SLOT</td>
        <td>MENTOR MEET</td>
        <td>MENTOR MEET</td>
        <td>MENTOR MEET</td>
        <td>FREE SLOT</td>
        <td>MENTOR MEET</td>
      </tr>

      <tr>
        <td>1:00–1:14</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
      </tr>

      <tr>
        <td>1:15–2:44</td>
        <td>THEORY OF COMPUTATION</td>
        <td>FWAD</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>PMP</td>
        <td>THEORY OF COMPUTATION</td>
      </tr>

      <tr>
        <td>2:45–2:59</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
      </tr>

      <tr>
        <td>3:00–4:29</td>
        <td>FREE SLOT</td>
        <td>BASIC FINANCIAL ACCOUNTING</td>
        <td>BASIC FINANCIAL ACCOUNTING</td>
        <td>THEORY OF COMPUTATION</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
      </tr>

    </table>

  </div>

  <!-- SUBJECT DETAILS TABLE -->

  <table class="subjects">

    <tr>
      <th>S.NO</th>
      <th>SUBJECT NAME</th>
    </tr>

    <tr>
      <td>1.</td>
      <td>INTRODUCTION TO MACHINE LEARNING</td>
    </tr>

    <tr>
      <td>2.</td>
      <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
    </tr>

    <tr>
      <td>3.</td>
      <td>PROGRAMMING MODULE PRACTICE</td>
    </tr>

    <tr>
      <td>4.</td>
      <td>SCOFT MENTOR MEET</td>
    </tr>

    <tr>
      <td>5.</td>
      <td>THEORY OF COMPUTATION</td>
    </tr>

    <tr>
      <td>6.</td>
      <td>BASIC FINANCIAL ACCOUNTING</td>
    </tr>

  </table>

</div>

</body>
</html>
```
# OUTPUT


<img width="1650" height="1120" alt="my_timetable_reference_style" src="https://github.com/user-attachments/assets/9cce7e50-0555-4ea5-b2ae-3e567f433519" />


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
