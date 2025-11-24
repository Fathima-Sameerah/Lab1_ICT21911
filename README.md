# 🎓 Student Course Portal – Microservices Project

**Author:** *Fathima Sameerah ICT21911*  

This project implements a **Student Course Portal** using **Microservices Architecture**.  
Each service runs independently, has its own **H2 database**, and communicates via **REST APIs**.

---

## 📌 Microservices Overview

| Service Name         | Port |
|----------------------|------|
| Student Service      | 8081 |
| Course Service       | 8082 |
| Enrollment Service   | 8083 |
| Result Service       | 8084 |
| Notification Service | 8085 |

---

## ✔️ Prerequisites

Ensure the following are installed:

### **Java 17**
```sh
java -version
````

### **Maven**

```sh
mvn -version
```

### **Recommended VS Code Extensions**

* Spring Boot Extension Pack
* Maven for Java
* Java Developer Pack
* H2 Database Tools

---

## 🗄️ H2 Database Consoles

Each microservice uses its own in-memory H2 database.

| Service      | H2 Console URL                                                       |
| ------------ | -------------------------------------------------------------------- |
| Student      | [http://localhost:8081/h2-console](http://localhost:8081/h2-console) |
| Course       | [http://localhost:8082/h2-console](http://localhost:8082/h2-console) |
| Enrollment   | [http://localhost:8083/h2-console](http://localhost:8083/h2-console) |
| Result       | [http://localhost:8084/h2-console](http://localhost:8084/h2-console) |
| Notification | [http://localhost:8085/h2-console](http://localhost:8085/h2-console) |

---

## 🚀 Running the Microservices

⚠️ **Important:** Open each microservice in its own terminal window and run separately.

---

### **1️⃣ Student Service (Port 8081)**

Navigate to:

```
student-service/
```

Run:

```sh
mvn spring-boot:run
```

---

### **2️⃣ Course Service (Port 8082)**

Navigate to:

```
course-service/
```

Run:

```sh
mvn spring-boot:run
```

---

### **3️⃣ Enrollment Service (Port 8083)**

Navigate to:

```
enrollment-service/
```

Run:

```sh
mvn spring-boot:run
```

⚠️ Start **Student Service** and **Course Service** first because Enrollment depends on them.

---

### **4️⃣ Result Service (Port 8084)**

Navigate to:

```
result-service/
```

Run:

```sh
mvn spring-boot:run
```

---

### **5️⃣ Notification Service (Port 8085)**

Navigate to:

```
notification-service/
```

Run:

```sh
mvn spring-boot:run
```

---

## 🧪 API Testing (Postman)

### 📘 **Student Service**

| Method | Endpoint         | Description       |
| ------ | ---------------- | ----------------- |
| GET    | `/students`      | Get all students  |
| POST   | `/students`      | Add a new student |
| GET    | `/students/{id}` | Get student by ID |

---

### 📗 **Course Service**

| Method | Endpoint        | Description      |
| ------ | --------------- | ---------------- |
| GET    | `/courses`      | Get all courses  |
| POST   | `/courses`      | Add a course     |
| GET    | `/courses/{id}` | Get course by ID |

---

### 📙 **Enrollment Service**

| Method | Endpoint                    | Description                 |
| ------ | --------------------------- | --------------------------- |
| POST   | `/enrollments`              | Enroll a student            |
| GET    | `/enrollments/student/{id}` | Get a student's enrollments |

---

### 📕 **Result Service**

| Method | Endpoint                | Description              |
| ------ | ----------------------- | ------------------------ |
| POST   | `/results`              | Add a result             |
| GET    | `/results/student/{id}` | Get results of a student |

---

### 📫 **Notification Service**

| Method | Endpoint             | Description                  |
| ------ | -------------------- | ---------------------------- |
| POST   | `/notify/enrollment` | Send enrollment notification |

---

## 🎯 Summary

This project demonstrates:

* Independent microservices
* Communication via REST
* Individual H2 databases
* Clean architecture for learning & extension
* Easy API testing with Postman

---

```

If you want, I can also add:
✅ Architecture diagram  
✅ API examples with JSON bodies  
✅ Screenshots section  
Just tell me Samee sweet! 😊
```
