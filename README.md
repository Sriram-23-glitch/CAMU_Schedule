# Ex08 CAMU Schedule using Bootstrap
## Date: 18/12/2026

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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule - S. Sriram</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-white">

    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
            <div class="navbar-nav ms-auto">
                <a class="nav-link active" href="#">Home</a>
                <a class="nav-link" href="#schedule">Timetable</a>
                <a class="nav-link" href="#">Profile</a>
                <a class="nav-link" href="#">Logout</a>
            </div>
        </div>
    </nav>

    <div class="container my-4" id="schedule">
        <div class="text-center mb-4">
            <h2 class="fw-bold">CAMU Schedule - S. Sriram (26019657)</h2>
            <p class="text-muted mb-0">Saveetha Engineering College | CSE</p>
        </div>

        <div class="table-responsive">
            <table class="table table-bordered table-striped text-center align-middle">
                <thead class="table-dark">
                    <tr>
                        <th>Day</th>
                        <th>8-10</th>
                        <th>10-12</th>
                        <th>12-1</th>
                        <th>1-3</th>
                        <th>3-5</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="fw-bold">MONDAY</td>
                        <td><span class="badge bg-primary">Python</span></td>
                        <td><span class="badge bg-success">HTML</span></td>
                        <td><span class="badge bg-warning text-dark">Lunch</span></td>
                        <td><span class="badge bg-info text-dark">MySQL</span></td>
                        <td><span class="badge bg-danger">Lab</span></td>
                    </tr>
                    <tr>
                        <td class="fw-bold">TUESDAY</td>
                        <td><span class="badge bg-danger">Lab</span></td>
                        <td><span class="badge bg-primary">Python</span></td>
                        <td><span class="badge bg-warning text-dark">Lunch</span></td>
                        <td><span class="badge bg-secondary">Free Slot</span></td>
                        <td><span class="badge bg-success">HTML</span></td>
                    </tr>
                    <tr>
                        <td class="fw-bold">WEDNESDAY</td>
                        <td><span class="badge bg-success">HTML</span></td>
                        <td><span class="badge bg-info text-dark">MySQL</span></td>
                        <td><span class="badge bg-warning text-dark">Lunch</span></td>
                        <td><span class="badge bg-primary">Python</span></td>
                        <td><span class="badge bg-secondary">Free Slot</span></td>
                    </tr>
                    <tr>
                        <td class="fw-bold">THURSDAY</td>
                        <td><span class="badge bg-info text-dark">MySQL</span></td>
                        <td><span class="badge bg-danger">Lab</span></td>
                        <td><span class="badge bg-warning text-dark">Lunch</span></td>
                        <td><span class="badge bg-success">HTML</span></td>
                        <td><span class="badge bg-primary">Python</span></td>
                    </tr>
                    <tr>
                        <td class="fw-bold">FRIDAY</td>
                        <td><span class="badge bg-primary">Python</span></td>
                        <td><span class="badge bg-secondary">Free Slot</span></td>
                        <td><span class="badge bg-warning text-dark">Lunch</span></td>
                        <td><span class="badge bg-danger">Lab</span></td>
                        <td><span class="badge bg-info text-dark">MySQL</span></td>
                    </tr>
                    <tr>
                        <td class="fw-bold">SATURDAY</td>
                        <td><span class="badge bg-secondary">Free Slot</span></td>
                        <td><span class="badge bg-success">HTML</span></td>
                        <td><span class="badge bg-warning text-dark">Lunch</span></td>
                        <td><span class="badge bg-info text-dark">MySQL</span></td>
                        <td><span class="badge bg-primary">Python</span></td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <footer class="border-top text-center py-3 text-muted small">
        &copy; 2026 Saveetha Engineering College | 26019657
    </footer>

</body>
</html>


## OUTPUT:

<img width="2688" height="1512" alt="camu" src="https://github.com/user-attachments/assets/908bd1ec-0dd7-4310-b92e-1c1796a6bb57" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
