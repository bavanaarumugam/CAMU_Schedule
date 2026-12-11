# Ex08 CAMU Schedule using Bootstrap
## Date:11/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
bootstrapCAMU_Schedule.html
<html>
<head>
    <title>College Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
<h1>SLOT TIME TABLE - BAVANA(26018921)</h1>
<table class="table" align="center">
<tr class="bg-success">
    <th >Day/Time</th>
    <th>Monday</th>
    <th>Tuesday</th>
    <th>Wednesday</th>
    <th>Thursday</th>
    <th>Friday</th>
    <th>Saturday</th>
</tr>
<tr class="bg-light">
    <th >8-10</th>
    <th >8-10</th>
    <td>CDS</td>
    <td>Python</td>
    <td>Python</td>
    <td colspan="3" align="center">FREE SLOT</td>
</tr>
<tr class="bg-danger">
    <th>10-12</th>
    <td>Maths</td>
    <td>FWAD</td>
    <td colspan="2" align="center">FREE SLOT</td>
    <td>FWAD</td>
    <td>FREE SLOT</td>
</tr>
<tr class="bg-light">
    <th>12-1</th>
    <td colspan="6"  align="center">L U N C H</td>
</tr>
<tr class="bg-danger">
    <th>1-3</th>
    <td>FWAD</td>
    <td>Maths</td>
    <td>FREE SLOT</td>
    <td>English</td>
    <td colspan="2" align="center">FREE SLOT</td>
</tr>
<tr class="bg-light">
    <th>3-5</th>
    <td>EDM</td>
    <td>English</td>
    <td>BEEE</td>
    <td>FREE SLOT</td>
    <td>EDM</td>
    <td>Python</td>
</tr>
</table>
<br><br>
<table class="table" align="center" >
<tr class="bg-success">
    <th>S.No.</th>
    <th>Subject Code</th>
    <th>Subject Name</th>
</tr>
<tr class="bg-light">
    <td>1</td>
    <td>19EY708</td>
    <td>Career Development Skills</td>
</tr>
<tr class="bg-primary">
    <td>2</td>
    <td>19AI301</td>
    <td>Python Programming</td>
</tr>
<tr class="bg-light">
    <td>3</td>
    <td>19AI414</td>
    <td>Fundamentals of Web Application Development</td>
</tr>
<tr  class="bg-primary">
    <td>4</td>
    <td>19MA201</td>
    <td>Calculus and Matrix Algebra</td>
</tr>
<tr class="bg-light">
    <td>5</td>
    <td>19EN101</td>
    <td>Communicative English</td>
</tr>
<tr class="bg-primary">
    <td>6</td>
    <td>19EE305</td>
    <td>Basic Electrical,Electronics and Measurement Engineering</td>
</tr>
<tr class="bg-light" >
    <td>7</td>
    <td>19AI302</td>
    <td>Engineering Design and Modelling</td>
</tr>
</table>
</body>
</html>

```

## OUTPUT:
webpage
![alt text](image.png)
serverpage
![alt text](image-1.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
