# 🎓 Student Registration System using Django & MySQL

A simple **Student Registration System** developed using **Python Django and MySQL**.

This project provides a web-based **Sign Up / Student Registration form** where users can enter their username, password, contact number, email, and address. The submitted information is stored in a MySQL database.

---

## 📌 Project Description

The **Student Registration System** is a beginner-friendly Django web application created to understand how a Django application communicates with a MySQL database.

The project demonstrates:

* Django project and app creation
* HTML templates
* Django views and URL routing
* MySQL database connectivity
* Student registration
* Form data handling
* Storing user information in a MySQL database

---

## 🛠️ Technologies Used

| Technology | Purpose                 |
| ---------- | ----------------------- |
| Python     | Backend programming     |
| Django     | Web framework           |
| MySQL      | Database                |
| HTML       | Frontend                |
| CSS        | Web page styling        |
| VS Code    | Development environment |

---

## ✨ Features

* 📝 Student Sign Up form
* 👤 Username registration
* 🔐 Password field
* 📱 Contact number
* 📧 Email address
* 🏠 Address
* 🗄️ MySQL database storage
* 🔗 Django URL routing
* 🌐 Web-based user interface
* 💾 Automatic ID generation

---

## 📂 Project Structure

```text
student/
│
├── db.sqlite3
├── manage.py
├── urls.py
│
├── student/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── studentapp/
│   ├── migrations/
│   │   └── __init__.py
│   │
│   ├── templates/
│   │   ├── index.html
│   │   └── signup.html
│   │
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
│
├── output.png
└── README.md
```

---

## 🗄️ MySQL Database Setup

Start MySQL and create the database:

```sql
CREATE DATABASE student;
```

Select the database:

```sql
USE student;
```

Create the `users` table:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(100) NOT NULL,
    password VARCHAR(255) NOT NULL,
    contact VARCHAR(15) NOT NULL,
    email VARCHAR(100) NOT NULL,
    address VARCHAR(255) NOT NULL
);
```

Check the table:

```sql
SHOW TABLES;
```

View registered students:

```sql
SELECT * FROM users;
```

### Example Database Output

```text
+----+----------+----------+------------+-----------------+----------+
| id | username | password | contact    | email           | address  |
+----+----------+----------+------------+-----------------+----------+
|  1 | Manu     | 12345    | 9863215626 | v@gmail.com     | kdp      |
|  2 | lakshmi  | 8965     | 63057894   | lucky@gmail.com | chittoor |
+----+----------+----------+------------+-----------------+----------+
```

---

## ⚙️ Django Project Setup

### 1. Create the Django Project

```bash
django-admin startproject student
```

Move into the project:

```bash
cd student
```

### 2. Create the Django Application

```bash
django-admin startapp studentapp
```

### 3. Open the Project in VS Code

```bash
code .
```
---

## 🌐 Templates

The project contains two HTML templates:

```text
studentapp/templates/
│
├── index.html
└── signup.html
```

These templates provide the web interface for the student registration system.

The Sign Up form collects:

* Username
* Password
* Contact
* Email
* Address

---

## ▶️ How to Run

### Step 1 — Start MySQL

Make sure your MySQL Server is running.

### Step 2 — Open the Project

```bash
cd student
```

### Step 3 — Run the Django Server

```bash
python manage.py runserver
```

### Step 4 — Open the Application

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

### Step 5 — Register a Student

Enter the required details in the **Sign Up** form and submit the registration.

The information is then stored in the MySQL `users` table.

---

## 🔄 Project Workflow

```text
User
  ↓
Django Web Application
  ↓
Sign Up Form
  ↓
HTML Template
  ↓
Django View
  ↓
MySQL Database
  ↓
users Table
  ↓
Registered Student Data
```

---

## 🖥️ Application Output

### Student Registration / Sign Up Page

![Student Registration System](output.png)

The application provides a simple web interface where students can enter their registration details.

---

## 🗃️ MySQL Output

After submitting the registration form, the student information is stored in the MySQL database.

Run:

```sql
USE student;

SELECT * FROM users;
```

to view all registered student records.

---

## 🎯 Learning Outcomes

Through this project, I learned:

* Creating a Django project
* Creating a Django application
* Creating HTML templates
* Django URL routing
* Django views
* Connecting Django with MySQL
* Creating MySQL databases and tables
* Handling form data
* Inserting data into a database
* Running a Django development server
* Basic web application development

---

## 🔐 Security Note

This project is created for **educational purposes**.

For a production application:

* Passwords should never be stored as plain text.
* Django's built-in authentication and password hashing should be used.
* Database credentials should be stored securely.
* User input should be properly validated.
* Sensitive information should not be uploaded to GitHub.

---

## 🚀 Future Enhancements

The project can be improved by adding:

* 🔐 User Login and Logout
* 👤 Django Authentication
* 🔑 Secure Password Hashing
* 📋 Student Records Page
* ✏️ Update Student Details
* 🗑️ Delete Student Records
* 🔍 Search Students
* 🎨 Responsive UI
* 👨‍💼 Admin Dashboard
* 📊 Student Management Dashboard

---

## 👨‍💻 Author

**Kammineni Venkata Manasa**

### Project

**Student Registration System using Django & MySQL**

---

