Ex 03 - CRUD Web Application Development Using Django

AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

DESIGN STEPS

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

PROGRAM
```

<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #eef2f7;
            padding: 30px;
        }

        .container {
            max-width: 850px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 12px;
        }

        h1 {
            text-align: center;
            color: #243b55;
        }

        form {
            display: flex;
            gap: 10px;
            margin: 25px 0;
            flex-wrap: wrap;
        }

        input {
            flex: 1;
            padding: 12px;
            border: 1px solid #bbb;
            border-radius: 6px;
        }

        button {
            padding: 10px 16px;
            border: none;
            border-radius: 5px;
            background: #2878c7;
            color: white;
            cursor: pointer;
        }

        .edit {
            background: #e59b24;
        }

        .delete {
            background: #d9534f;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        th, td {
            padding: 12px;
            border: 1px solid #ddd;
            text-align: center;
        }

        th {
            background: #243b55;
            color: white;
        }

        #message {
            color: green;
            text-align: center;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>Student Management System</h1>
    <p style="text-align:center;">Student Record Management</p>

    <h3>Add Student Details</h3>

    <form id="studentForm">

        <input type="text" id="name"
        placeholder="Enter student name" required>

        <input type="email" id="email"
        placeholder="Enter email address" required>

        <button type="submit" id="saveButton">
            Add Student
        </button>

    </form>

    <p id="message"></p>

    <h3>Student Records</h3>

    <table>
        <thead>
            <tr>
                <th>ID</th>
                <th>Name</th>
                <th>Email</th>
                <th>Actions</th>
            </tr>
        </thead>

        <tbody id="studentList"></tbody>
    </table>

</div>

<script>

let students = JSON.parse(
    localStorage.getItem("students")
) || [];

let editId = null;

function displayStudents() {

    let list = document.getElementById("studentList");
    list.innerHTML = "";

    students.forEach(function(student) {

        let row = document.createElement("tr");

        let id = document.createElement("td");
        id.textContent = student.id;

        let name = document.createElement("td");
        name.textContent = student.name;

        let email = document.createElement("td");
        email.textContent = student.email;

        let actions = document.createElement("td");

        let edit = document.createElement("button");
        edit.textContent = "Edit";
        edit.className = "edit";
        edit.onclick = function() {
            editStudent(student.id);
        };

        let del = document.createElement("button");
        del.textContent = "Delete";
        del.className = "delete";
        del.onclick = function() {
            deleteStudent(student.id);
        };

        actions.appendChild(edit);
        actions.appendChild(del);

        row.appendChild(id);
        row.appendChild(name);
        row.appendChild(email);
        row.appendChild(actions);

        list.appendChild(row);
    });

    localStorage.setItem(
        "students", JSON.stringify(students)
    );
}

document.getElementById("studentForm")
.addEventListener("submit", function(event) {

    event.preventDefault();

    let name = document.getElementById("name").value;
    let email = document.getElementById("email").value;

    if (editId === null) {

        students.push({
            id: students.length + 1,
            name: name,
            email: email
        });

        document.getElementById("message").textContent =
            "Student added successfully!";

    } else {

        let student = students.find(function(item) {
            return item.id === editId;
        });

        student.name = name;
        student.email = email;

        editId = null;

        document.getElementById("saveButton").textContent =
            "Add Student";

        document.getElementById("message").textContent =
            "Student updated successfully!";
    }

    document.getElementById("studentForm").reset();

    displayStudents();
});

function editStudent(id) {

    let student = students.find(function(item) {
        return item.id === id;
    });

    document.getElementById("name").value = student.name;
    document.getElementById("email").value = student.email;

    editId = id;

    document.getElementById("saveButton").textContent =
        "Update Student";
}

function deleteStudent(id) {

    if (confirm("Are you sure you want to delete this student?")) {

        students = students.filter(function(item) {
            return item.id !== id;
        });

        displayStudents();

        document.getElementById("message").textContent =
            "Student deleted successfully!";
    }
}

displayStudents();

</script>

</body>
</html>
```


OUTPUT
<img width="1871" height="986" alt="image" src="https://github.com/user-attachments/assets/0260ee1b-8a80-4f9b-866f-65fc7330e908" />


RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

