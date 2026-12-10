# Project Responsive Web Design using Bootstrap
## Date:

## AIM:
To create a simplified clone of Dribbble (https://dribbble.com/) landing page.


## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Insert the necessary CSS and JavaScript files as external in order to use Bootstrap.

### Step 5:
Create a HTML file and include the needed Bootstrap components.

### Step 6:
Publish the website in the LocalHost.

## PROGRAM :
```
html 

{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Timetable</title>

    <!-- Bootstrap CSS -->
    <link
        href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
        rel="stylesheet"
    >

    <style>
        body {
            background-color: #f4f7fc;
            font-family: Arial, sans-serif;
        }

        .navbar,
        footer {
            background-color: #212529;
        }

        .page-header {
            padding: 35px 15px;
            color: white;
            background: linear-gradient(135deg, #0d6efd, #6610f2);
            border-radius: 12px;
        }

        .section-title {
            color: #0d6efd;
            font-weight: bold;
        }

        .table th,
        .table td {
            vertical-align: middle;
        }

        .table th {
            white-space: nowrap;
        }

        .lunch {
            min-width: 40px;
            background-color: #ffc107 !important;
            color: #212529;
            font-weight: bold;
            writing-mode: vertical-rl;
            text-orientation: upright;
        }

        .free-slot {
            background-color: #d1e7dd !important;
        }

        footer {
            margin-top: 40px;
            padding: 20px;
            color: white;
        }
    </style>
</head>

<body>
    <!-- Navigation bar -->
    <nav class="navbar navbar-expand-lg navbar-dark">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#home">
                Student Timetable
            </a>

            <button
                class="navbar-toggler"
                type="button"
                data-bs-toggle="collapse"
                data-bs-target="#navbarMenu"
                aria-controls="navbarMenu"
                aria-expanded="false"
                aria-label="Toggle navigation"
            >
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbarMenu">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="#home" aria-current="page">
                            Home
                        </a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#timetable">Timetable</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#subjects">Subjects</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Main content -->
    <main class="container my-4" id="home">
        <!-- Page heading -->
        <header class="page-header text-center mb-4">
            <img
                src="{% static 'images/college-logo.png' %}"
                class="img-fluid mb-3"
                alt="College logo"
                style="max-height: 120px;">

            <h1 class="fw-bold h2">SLOT TIME TABLE</h1>
            <h2 class="h5">STUDENT NAME - ROLL NO.</h2>
            <p class="mb-0">Academic Weekly Schedule</p>
        </header>

        <!-- Weekly timetable -->
        <section id="timetable" class="mb-5">
            <h2 class="section-title text-center mb-3">Weekly Timetable</h2>

            <div class="card shadow-sm">
                <div class="card-body">
                    <div class="table-responsive">
                        <table class="table table-bordered table-striped table-hover text-center align-middle">
                            <thead class="table-primary">
                                <tr>
                                    <th scope="col">Day</th>
                                    <th scope="col">8-10</th>
                                    <th scope="col">10-12</th>
                                    <th scope="col">12-1</th>
                                    <th scope="col">1-3</th>
                                    <th scope="col">3-5</th>
                                </tr>
                            </thead>

                            <tbody>
                                <tr>
                                    <th scope="row">MONDAY</th>
                                    <td class="free-slot">FREE SLOT</td>
                                    <td>WEB APP</td>
                                    <td rowspan="6" class="lunch">LUNCH</td>
                                    <td>PYTHON</td>
                                    <td class="free-slot">FREE SLOT</td>
                                </tr>
                                <tr>
                                    <th scope="row">TUESDAY</th>
                                    <td class="free-slot">FREE SLOT</td>
                                    <td>STATISTICS</td>
                                    <td>ENGLISH</td>
                                    <td class="free-slot">FREE SLOT</td>
                                </tr>
                                <tr>
                                    <th scope="row">WEDNESDAY</th>
                                    <td class="free-slot">FREE SLOT</td>
                                    <td class="free-slot">FREE SLOT</td>
                                    <td>MENTOR</td>
                                    <td class="free-slot">FREE SLOT</td>
                                </tr>
                                <tr>
                                    <th scope="row">THURSDAY</th>
                                    <td>MACHINE</td>
                                    <td>STATISTICS</td>
                                    <td>ENGLISH</td>
                                    <td class="free-slot">FREE SLOT</td>
                                </tr>
                                <tr>
                                    <th scope="row">FRIDAY</th>
                                    <td>MACHINE</td>
                                    <td>PYTHON</td>
                                    <td>C PROGRAM</td>
                                    <td class="free-slot">FREE SLOT</td>
                                </tr>
                                <tr>
                                    <th scope="row">SATURDAY</th>
                                    <td>STATISTICS</td>
                                    <td>C PROGRAM</td>
                                    <td class="free-slot">FREE SLOT</td>
                                    <td>WEB APP</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- Subject details -->
        <section id="subjects" class="mb-5">
            <h2 class="section-title text-center mb-3">Subject Details</h2>

            <div class="card shadow-sm">
                <div class="card-body">
                    <div class="table-responsive">
                        <table class="table table-bordered table-hover text-center">
                            <thead class="table-dark">
                                <tr>
                                    <th scope="col">S.NO</th>
                                    <th scope="col">SUBJECT CODE</th>
                                    <th scope="col">SUBJECT NAME</th>
                                </tr>
                            </thead>

                            <tbody>
                                <tr>
                                    <th scope="row">1</th>
                                    <td>4S3-1</td>
                                    <td>PYTHON PROGRAMMING</td>
                                </tr>
                                <tr>
                                    <th scope="row">2</th>
                                    <td>4V1-2</td>
                                    <td>COMMUNICATION ENGLISH</td>
                                </tr>
                                <tr>
                                    <th scope="row">3</th>
                                    <td>4I3-1</td>
                                    <td>INTRODUCTION TO MACHINE LEARNING</td>
                                </tr>
                                <tr>
                                    <th scope="row">4</th>
                                    <td>4L1-1</td>
                                    <td>FUNDAMENTALS OF C PROGRAMMING</td>
                                </tr>
                                <tr>
                                    <th scope="row">5</th>
                                    <td>4M3-1</td>
                                    <td>STATISTICS AND NUMERICAL METHODS</td>
                                </tr>
                                <tr>
                                    <th scope="row">6</th>
                                    <td>6J1-1</td>
                                    <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="text-center">
        <div class="container">
            <h2 class="h5">Student Timetable</h2>
            <p class="mb-1">Designed using HTML, CSS and Bootstrap 5</p>
            <p class="mb-0">&copy; 2026 Student Timetable. All Rights Reserved.</p>
        </div>
    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

## OUTPUT:
<img width="1202" height="905" alt="WhatsApp Image 2026-12-10 at 6 49 19 PM" src="https://github.com/user-attachments/assets/a524c598-31a5-435c-84ec-1d0b4c0fa033" />


## RESULT:
The Project for responsive web design using Bootstrap is completed successfully.
