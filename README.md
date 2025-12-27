📘 feedback-Pulse

Teacher-Student Feedback System

A simple PHP web application to collect and manage feedback from students. Students can submit feedback, and administrators can view/manage submissions. Built with PHP, MySQL, HTML, and CSS.

🔧 Features

✔ User login/logout system
✔ Student feedback submission
✔ Multiple feedback steps/screens
✔ Admin dashboard to view collected feedback
✔ Database-driven (MySQL)
✔ Clean and responsive UI

🚀 Getting Started

These instructions will help you run this project locally.

📋 Prerequisites

Make sure you have:

PHP (>= 7.0)

Apache or any local server (XAMPP, WAMP, MAMP)

MySQL / MariaDB

Browser (Chrome, Firefox, etc.)

🗂️ Project Structure
db/                        # Database related files
facultyfeedback/          # Probably functionality for faculty
admin.png                 # Screenshot for admin panel
changePass.php            # Password update
compindex.php             # Company / component index
configASL.php             # Configuration
contact.html              # Contact page
db_connection.php         # DB connection
feedback*.php             # Feedback workflow steps
feeds*.php                # View feedback files
home.php                  # Home page
index.php                 # Login page
mainhome.html             # Main home
manageFaculty.php         # Faculty management
view_feedback.php         # View feedback submissions
style.css / styles.css    # Styling
feedback_db.sql           # Database schema

🛠 Setup Instructions

Clone or download the repository

git clone https://github.com/suryanaidu6737/feedback-Pulse.git


Create Database

Import feedback_db.sql into your MySQL:

phpMyAdmin → Import → select SQL file

Configure Database Connection

Open db_connection.php

Set your DB credentials:

$servername = "localhost";
$username = "root";
$password = "";
$dbname = "feedback_db";


Start Local Server

Put project in htdocs (XAMPP) or workspace directory

Open browser: http://localhost/feedback-Pulse

🧑‍💻 How It Works
Student Workflow

Open app in browser

Student login / signup

Fill out feedback form

Submit feedback

View confirmation

Admin Workflow

Login as admin

View all feedback submissions

Manage/edit/delete feedback entries

🧾 Database

The database SQL schema is in feedback_db.sql. It contains tables for:

Students/Users

Feedback entries

(Optional) Faculty / admin

Be sure to review the SQL file to understand table structures.
