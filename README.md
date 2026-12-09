# Ex08 CAMU Schedule using Bootstrap
## Date:09-12-2026
## Ref no.:26018167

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
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>College Slot Timetable</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">

    <style>
        body {
            background-color: #f5f5f5;
            font-family: Arial, sans-serif;
        }

        h2 {
            color: #234d75;
            font-weight: bold;
        }

        .table th {
            background-color: #234d75;
            color: white;
            text-align: center;
            padding: 12px;
        }

        .table td {
            text-align: center;
            padding: 12px;
            font-size: 16px;
        }

        .python {
            background-color: #dceaf7 !important;
        }

        .fwad {
            background-color: #e8e8e8 !important;
        }

        .calculus {
            background-color: #e1f0e2 !important;
        }

        .japanese {
            background-color: #fce8c8 !important;
        }

        .ca {
            background-color: #e8e0f5 !important;
        }

        .beee {
            background-color: #f5dfd8 !important;
        }

        .cds {
            background-color: #e0edf0 !important;
        }
    </style>

</head>

<body>

<div class="container my-4">

    <!-- College Logo -->
    

    <!-- Heading -->
    <h2 class="text-center mb-4">
        CAMU Schedule Suman.M (26018167)
    </h2>

    <!-- Timetable -->
    <div class="card shadow mb-5">

        <div class="card-header text-center text-white"
             style="background-color:#234d75;">
            <h4 class="mb-0">College Slot Timetable</h4>
        </div>

        <div class="card-body">

            <div class="table-responsive">

                <table class="table table-bordered table-hover align-middle">

                    <thead>
                        <tr>
                            <th>Day</th>
                            <th>8:00–9:30</th>
                            <th>9:45–11:15</th>
                            <th>1:15–2:45</th>
                            <th>3:00–4:30</th>
                        </tr>
                    </thead>

                    <tbody>

                        <tr>
                            <td><b>Monday</b></td>
                            <td class="python">Python</td>
                            <td class="fwad">FWAD</td>
                            <td></td>
                            <td></td>
                        </tr>

                        <tr>
                            <td><b>Tuesday</b></td>
                            <td class="python">Python</td>
                            <td class="ca">CA</td>
                            <td></td>
                            <td></td>
                        </tr>

                        <tr>
                            <td><b>Wednesday</b></td>
                            <td class="python">Python</td>
                            <td></td>
                            <td></td>
                            <td class="calculus">Calculus</td>
                        </tr>

                        <tr>
                            <td><b>Thursday</b></td>
                            <td class="ca">CA</td>
                            <td></td>
                            <td class="japanese">Japanese</td>
                            <td class="fwad">FWAD</td>
                        </tr>

                        <tr>
                            <td><b>Friday</b></td>
                            <td></td>
                            <td></td>
                            <td class="japanese">Japanese</td>
                            <td class="beee">BEEE</td>
                        </tr>

                        <tr>
                            <td><b>Saturday</b></td>
                            <td class="calculus">Calculus</td>
                            <td class="cds">CDS</td>
                            <td></td>
                            <td class="fwad">FWAD</td>
                        </tr>

                    </tbody>

                </table>

            </div>

        </div>
    </div>


    <!-- Subject Details Heading -->
    <h2 class="text-center mb-4">
        Subject Details
    </h2>

    <!-- Subject Details Table -->
    <div class="card shadow mb-4">

        <div class="card-header text-center text-white"
             style="background-color:#234d75;">
            <h4 class="mb-0">Subject Information</h4>
        </div>

        <div class="card-body">

            <div class="table-responsive">

                <table class="table table-bordered table-striped table-hover align-middle">

                    <thead>
                        <tr>
                            <th>S. No.</th>
                            <th>Subject Code</th>
                            <th>Subject Name</th>
                        </tr>
                    </thead>

                    <tbody>

                        <tr>
                            <td>1.</td>
                            <td>119EE305</td>
                            <td class="text-start">
                                Basic Electrical,Electroins and Measurement Engineering (BEEE)
                            </td>
                        </tr>

                        <tr>
                            <td>2.</td>
                            <td>19AI301</td>
                            <td class="text-start">
                                Python Programming
                            </td>
                        </tr>

                        <tr>
                            <td>3.</td>
                            <td>19CS305</td>
                            <td class="text-start">
                                Computer Architecture (CA)
                            </td>
                        </tr>

                        <tr>
                            <td>4.</td>
                            <td>19AI414</td>
                            <td class="text-start">
                                Fundamental of Web Application and Development (FWAD)
                            </td>
                        </tr>

                        <tr>
                            <td>5.</td>
                            <td>19GE624</td>
                            <td class="text-start">
                                Japanese Language N5 Basic (JAPANESE)
                            </td>
                        </tr>

                        <tr>
                            <td>6.</td>
                            <td>19MA201</td>
                            <td class="text-start">
                                Calculus and Matrix Algebra (MAT)
                            </td>
                        </tr>

                        <tr>
                            <td>7.</td>
                            <td>19EY708</td>
                            <td class="text-start">
                                Career Development Skills (CDS)
                            </td>
                        </tr>

                    </tbody>

                </table>

            </div>

        </div>
    </div>

</div>

<!-- Bootstrap JavaScript -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">
</script>

</body>
</html>

~~~
## OUTPUT:
![alt text](<Screenshot 2026-12-09 232441.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
