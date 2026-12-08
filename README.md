# Project Responsive Web Design using Bootstrap
## Date: 08/12/2026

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
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light d-flex flex-column min-vh-100">

  <!-- Navigation Bar -->
  <nav class="navbar navbar-expand-lg navbar-dark bg-primary shadow-sm">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
      <span class="navbar-text text-white-50 d-none d-sm-inline">
        TIMETABLE I 2026-2027 - ODD-JUNIOR
      </span>
    </div>
  </nav>

  <!-- Main Content -->
  <main class="container-fluid px-3 px-md-5 my-4 flex-grow-1">
    <div class="card shadow-sm border-0">
      <div class="card-body p-4">
        <div class="d-flex flex-column flex-md-row justify-content-between align-items-md-center mb-4">
          <div>
            <h2 class="h4 fw-bold text-dark mb-1">Daily Class Timetable</h2>
            <p class="text-muted mb-0">Academic Year 2026–2027 | Odd-Junior (Jul 27, 2026 – Dec 19, 2026)</p>
          </div>
          <span class="badge bg-info text-dark fs-6 mt-2 mt-md-0">19AI414 - Student Portal</span>
        </div>

        <!-- Responsive Bootstrap Table -->
        <div class="table-responsive">
          <table class="table table-bordered table-striped table-hover align-middle text-center mb-0">
            <thead class="table-dark">
              <tr>
                <th scope="col">Day / Time</th>
                <th scope="col">08:00 AM - 09:00 AM</th>
                <th scope="col">09:00 AM - 10:00 AM</th>
                <th scope="col">10:00 AM - 11:00 AM</th>
                <th scope="col">11:00 AM - 12:00 PM</th>
                <th scope="col">12:00 PM - 01:00 PM</th>
                <th scope="col">01:00 PM - 02:00 PM</th>
                <th scope="col">02:00 PM - 03:00 PM</th>
                <th scope="col">03:00 PM - 04:00 PM</th>
                <th scope="col">04:00 PM - 05:00 PM</th>
              </tr>
            </thead>
            <tbody>
              <!-- Monday -->
              <tr>
                <th scope="row" class="table-secondary">Monday</th>
                <td colspan="2" class="table-primary fw-medium">Computer Architecture</td>
                <td colspan="2" class="table-info fw-medium">Basic Electrical, Electronics and Measurement Engineering</td>
                <td rowspan="6" class="table-warning fw-semibold">Lunch Break</td>
                <td colspan="2" class="text-muted">-</td>
                <td colspan="2" class="table-success fw-medium">Engineering Design and Modelling</td>
              </tr>

              <!-- Tuesday -->
              <tr>
                <th scope="row" class="table-secondary">Tuesday</th>
                <td colspan="2" class="table-primary fw-medium">Python Programming</td>
                <td colspan="2" class="table-info fw-medium">Fundamentals of Web Application Development</td>
                <td colspan="2" class="table-info fw-medium">Fundamentals of Web Application Development</td>
                <td colspan="2" class="table-success fw-medium">Engineering Design and Modelling</td>
              </tr>

              <!-- Wednesday -->
              <tr>
                <th scope="row" class="table-secondary">Wednesday</th>
                <td colspan="2" class="table-primary fw-medium">Python Programming</td>
                <td colspan="2" class="text-muted">-</td>
                <td colspan="2" class="table-secondary fw-medium">Mentor Meet</td>
                <td colspan="2" class="table-success fw-medium">Calculus and Matrix Algebra</td>
              </tr>

              <!-- Thursday -->
              <tr>
                <th scope="row" class="table-secondary">Thursday</th>
                <td colspan="2" class="table-primary fw-medium">Public Speaking</td>
                <td colspan="2" class="text-muted">-</td>
                <td colspan="2" class="table-success fw-medium">Calculus and Matrix Algebra</td>
                <td colspan="2" class="text-muted">-</td>
              </tr>

              <!-- Friday -->
              <tr>
                <th scope="row" class="table-secondary">Friday</th>
                <td colspan="2" class="table-primary fw-medium">Computer Architecture</td>
                <td colspan="2" class="table-info fw-medium">Fundamentals of Web Application Development</td>
                <td colspan="2" class="text-muted">-</td>
                <td colspan="2" class="text-muted">-</td>
              </tr>

              <!-- Saturday -->
              <tr>
                <th scope="row" class="table-secondary">Saturday</th>
                <td colspan="2" class="text-muted">-</td>
                <td colspan="2" class="table-info fw-medium">Career Development Skills</td>
                <td colspan="2" class="table-primary fw-medium">Public Speaking</td>
                <td colspan="2" class="table-success fw-medium">Python Programming</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </main>

  <!-- Footer -->
  <footer class="bg-dark text-white text-center py-3 mt-auto">
    <div class="container">
      <p class="mb-0 small">Designed by <strong>DEVANDIRA PRASAD M</strong> | 19AI414 - Responsive Web Design using Bootstrap</p>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

## OUTPUT:

![alt text](<Screenshot 2026-12-08 104503.png>)


## RESULT:
The Project for responsive web design using Bootstrap is completed successfully.
