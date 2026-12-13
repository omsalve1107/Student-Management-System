Student Management System
A web-based Student Management System built with Java and Spring Boot. The application provides basic CRUD functionality for maintaining student records in a MySQL database.

Technologies Used
Java 17
Spring Boot
Spring MVC
Spring Data JPA
Hibernate
MySQL
Thymeleaf
Bootstrap 5
Maven
Features
Add a student
View the list of students
Update student details
Delete a student
Store student records in MySQL
Each student record contains a first name, last name, and email address.

Project Structure
src/main/java/in/sp/main/
├── StudentManagementSysetemApplication.java
├── controllers/
│   └── StudentController.java
├── entities/
│   └── Student.java
├── repository/
│   └── StudentRepository.java
└── services/
    ├── StudentService.java
    └── impl/
        └── StudentServiceImpl.java

src/main/resources/
├── application.properties
└── templates/
    ├── students.html
    ├── create_student.html
    └── edit_student.html
Prerequisites
JDK 17
MySQL Server
IntelliJ IDEA, Eclipse, or another Java IDE
Maven (or use the included Maven Wrapper)
Setup and Run
Clone this repository:

git clone YOUR_REPOSITORY_URL
cd Student_Management_Sysetem
Create the database in MySQL:

CREATE DATABASE Student_Management_System;
Configure your local database credentials using environment variables.

Windows PowerShell:

$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_mysql_password"
macOS/Linux:

export DB_USERNAME="root"
export DB_PASSWORD="your_mysql_password"
Optionally set DB_URL if your MySQL server uses a different host, port, or database. Do not commit real credentials to GitHub.

Run the application from the project directory:

Windows:

.\mvnw.cmd spring-boot:run
macOS/Linux:

./mvnw spring-boot:run
Alternatively, import the project as a Maven project in your IDE and run StudentManagementSysetemApplication.java.

Open the application:

http://localhost:2030/students

Database Configuration
The database URL, username, and password are read from environment variables. The default URL points to a local MySQL instance and the Student_Management_System database.

Hibernate is configured with ddl-auto=update, so it updates the table schema when the application starts. For production deployments, use a managed schema migration approach instead.

Author
Om Salve
