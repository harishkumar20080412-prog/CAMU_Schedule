# Ex 08 CAMU Schedule using Bootstrap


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

~~~

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>CAMU Schedule</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

<nav class="navbar navbar-dark bg-primary">
    <div class="container-fluid">
        <a class="navbar-brand" href="#">CAMU Schedule</a>
    </div>
</nav>

<div class="container-fluid mt-3">

    <h2>Harish K</h2>

    <div class="table-responsive">
        <table class="table table-bordered table-striped table-primary">
            <thead>
                <tr>
                    <th>Time and Days</th>
                    <th>8:00-9:30</th>
                    <th>9:45-11:14</th>
                    <th>11:30-12:15</th>
                    <th>12:15-1:00</th>
                    <th>1:15-2:45</th>
                    <th>3:00-4:30</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <th>Monday</th>
                    <td>Engineering Design And Module</td>
                    <td>Basic Electrical,Electronics and Measurement Engineering</td>
                    <td>Mentor Meet</td>
                    <td>Python Program</td>
                    <td>-</td>
                    <td>-</td>
                </tr>
                <tr>
                    <th>Tuesday</th>
                    <td>Python Program</td>
                    <td>Calculus And Matrix</td>
                    <td>Mentor Meet</td>
                    <td>Web Application</td>
                    <td>-</td>
                    <td>-</td>
                </tr>
                <tr>
                    <th>Wednesday</th>
                    <td>Engineering design and Model</td>
                    <td>-</td>
                    <td>Mentor Meet</td>
                    <td>-</td>
                    <td>-</td>
                    <td>Fundamentals of Web Development</td>
                </tr>
                <tr>
                    <th>Thursday</th>
                    <td>Career Development</td>
                    <td>Computer Architecture</td>
                    <td>Mentor Meet</td>
                    <td>-</td>
                    <td>Fundamentals of Web Development</td>
                    <td></td>
                </tr>
                <tr>
                    <th>Friday</th>
                    <td>Python Program</td>
                    <td>-</td>
                    <td>Mentor Meet</td>
                    <td>-</td>
                    <td>-</td>
                    <td>Calculus and Matrix</td>
                </tr>
                <tr>
                    <th>Saturday</th>
                    <td>Computer Architecture</td>
                    <td>-</td>
                    <td>-</td>
                    <td>-</td>
                    <td>-</td>
                    <td>-</td>
                </tr>
            </tbody>
        </table>
    </div>

    <h3 class="mt-4">Subject Details</h3>

    <div class="table-responsive">
        <table class="table table-bordered table-striped table-hover">
            <thead>
                <tr>
                    <th>S.NO</th>
                    <th>Subject Code</th>
                    <th>Subject</th>
                </tr>
            </thead>
            <tbody>
                <tr><td>1</td><td>26ODJ148</td><td>Fundamentals of Web Application</td></tr>
                <tr><td>2</td><td>19CS305</td><td>Computer Architecture</td></tr>
                <tr><td>3</td><td>19CS547</td><td>Matrix and Calculus</td></tr>
                <tr><td>4</td><td>19AI301</td><td>Python Program</td></tr>
                <tr><td>5</td><td>19EY708</td><td>Career Development Skill</td></tr>
                <tr><td>6</td><td>19EE305</td><td>Basic Electrical,Electronics and Measurement Engineering</td></tr>
                
            </tbody>
        </table>
    </div>

</div>

<footer class="bg-primary text-white text-center p-3">
    Created by Harish K
</footer>

</body>
</html>
~~~

## OUTPUT:

<img width="1916" height="962" alt="image" src="https://github.com/user-attachments/assets/9095824d-c1f4-4fd3-9231-7f7fa0f7a24c" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
