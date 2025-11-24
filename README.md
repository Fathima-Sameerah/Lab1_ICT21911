🎓 Student Course Portal – Microservices Project

This project implements a Student Course Portal using a complete Microservices Architecture.
Each microservice runs independently, has its own H2 database, and communicates via REST APIs.

📌 Microservices Overview
Service Name	Port
Student Service	8081
Course Service	8082
Enrollment Service	8083
Result Service	8084
Notification Service	8085

Each service contains its own controller, service layer, repository, and entity classes.

✔️ Prerequisites

Make sure you have installed:

Java 17

Check version

java -version

Maven

Check version

mvn -version

VS Code Extensions (Recommended)

Spring Boot Extension Pack

Maven for Java

Java Developer Pack

H2 Database

🗄️ H2 Database Console

Each microservice uses an in-memory H2 database.

Service	H2 Console URL
Student	http://localhost:8081/h2-console

Course	http://localhost:8082/h2-console

Enrollment	http://localhost:8083/h2-console

Result	http://localhost:8084/h2-console

Notification	http://localhost:8085/h2-console
🚀 Running Each Microservice

⚠ Important: Open each microservice folder in a separate VS Code terminal and run individually.

1️⃣ Student Service (8081)

Folder:

student-service/


Run:

mvn spring-boot:run

2️⃣ Course Service (8082)

Folder:

course-service/


Run:

mvn spring-boot:run

3️⃣ Enrollment Service (8083)

Folder:

enrollment-service/


Run:

mvn spring-boot:run


⚠ Start Student (8081) and Course (8082) first because Enrollment calls them.

4️⃣ Result Service (8084)

Folder:

result-service/


Run:

mvn spring-boot:run

5️⃣ Notification Service (8085)

Folder:

notification-service/


Run:

mvn spring-boot:run

🧪 Testing APIs using Postman
📘 Student Service
Method	Endpoint	Description
GET	/students	Get all students
POST	/students	Add new student
GET	/students/{id}	Get student by ID
📗 Course Service
Method	Endpoint	Description
GET	/courses	Get all courses
POST	/courses	Add new course
GET	/courses/{id}	Get course by ID
📙 Enrollment Service
Method	Endpoint	Description
POST	/enrollments	Enroll a student
GET	/enrollments/student/{id}	Get enrollments for student
📕 Result Service
Method	Endpoint	Description
POST	/results	Add a result
GET	/results/student/{id}	Get results of a student
📫 Notification Service
Method	Endpoint	Description
POST	/notify/enrollment	Send enrollment notification
🎯 Summary

This microservice project demonstrates:

Independent services with separate databases

REST-based inter-service communication

H2 in-memory DB usage

Easy testing via Postman

Clean Microservices architecture suitable for learning & extension
