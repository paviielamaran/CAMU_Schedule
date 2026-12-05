# Ex08 CAMU Schedule using Bootstrap
## Date:05/12/2026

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

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>CAMU Schedule</title>

    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>

    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-inverse">
        <div class="container-fluid">
            <div class="navbar-header">
                <a class="navbar-brand" href="#">CAMU Schedule</a>
            </div>
        </div>
    </nav>

    <div class="container-fluid">

        <h2 class="text-center text-primary">
            TIME TABLE - PAVITHRA E (26018107)
        </h2>

        <br>

        <!-- Main Timetable -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr class="bg-primary">
                    <th class="bg-primary">DAY/TIME</th>
                    <th class="bg-primary">MONDAY</th>
                    <th class="bg-primary">TUESDAY</th>
                    <th class="bg-primary">WEDNESDAY</th>
                    <th class="bg-primary">THURSDAY</th>
                    <th class="bg-primary">FRIDAY</th>
                    <th class="bg-primary">SATURDAY</th>
                </tr>

                <tr>
                    <th class="bg-warning">8.00am TO 9.30am</th>
                    <td>FWAD</td>
                    <td>FWAD</td>
                    <td>SNM</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>EDM</td>
                    <td>SNM</td>
                </tr>

                <tr>
                    <th class="bg-warning">9.45am TO 11.15am</th>
                    <td>BEEE</td>
                    <td>CDS</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                </tr>

                <tr>
                    <th class="bg-warning">11.30am TO 1.00pm</th>
                    <td colspan="6" class="bg-success text-center">
                        L U N C H / ECA-SCOFT-M
                    </td>
                </tr>

                <tr>
                    <th class="bg-warning">1.15pm TO 2.45pm</th>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>EDM</td>
                    <td>SE</td>
                    <td>FWAD</td>
                </tr>

                <tr>
                    <th class="bg-warning">3.00pm TO 4.30pm</th>
                    <td>CA</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>PP</td>
                    <td>CA</td>
                    <td>PP</td>
                    <td>PP</td>
                </tr>

            </table>

        </div>

        <br>

        <!-- Subject Details -->
        <h2 class="text-center text-primary">
            SUBJECT DETAILS
        </h2>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr class="bg-primary">
                    <th class="bg-primary">S. No.</th>
                    <th class="bg-primary">Subject Code</th>
                    <th class="bg-primary">Subject Name</th>
                </tr>

                <tr>
                    <td class="bg-primary">1.</td>
                    <td>19AI414</td>
                    <td>Fundamentals of Web Application Development (FWAD)</td>
                </tr>

                <tr>
                    <td class="bg-primary">2.</td>
                    <td>19AI302</td>
                    <td>Engineering Design and Modelling (EDM)</td>
                </tr>

                <tr>
                    <td class="bg-primary">3.</td>
                    <td>19MA211</td>
                    <td>Statistics and Numerical Methods (SNM)</td>
                </tr>

                <tr>
                    <td class="bg-primary">4.</td>
                    <td>19CS305</td>
                    <td>Computer Architecture (CA)</td>
                </tr>

                <tr>
                    <td class="bg-primary">5.</td>
                    <td>19AI301</td>
                    <td>Python Programming (PP)</td>
                </tr>

                <tr>
                    <td class="bg-primary">6.</td>
                    <td>19EY708</td>
                    <td>Career Development Skills (CDS)</td>
                </tr>

                <tr>
                    <td class="bg-primary">7.</td>
                    <td>19CS408</td>
                    <td>Software Engineering (SE)</td>
                </tr>

                <tr>
                    <td class="bg-primary">8.</td>
                    <td>ECA-SCOFT-M</td>
                    <td>SCOFT Mentor Meeting</td>
                </tr>

            </table>

        </div>

    </div>

    <!-- Footer -->
    <footer class="navbar-inverse text-center">
        <p class="text-center text-muted">
            Designed by Pavithra | B.Tech Information Technology
        </p>
    </footer>

</body>
</html>

```
## OUTPUT:

![alt text](<../Screenshot 2026-12-05 174209.png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
