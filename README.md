# PMR-System
This project is aims to create CRUD APIs for Patient Medical Record Database System.

In this repo I have created the restful api using nodejs, express and mysql for health records management system.

## MySQL configuration
Please create database by running DB/pmr_final.sql and make the changes in the config/db.config.js file.

In the project directory, you can run:

>npm install

This will install the dependencies inside node_modules

>node server.js OR nodemon start OR npm start

Runs the app in the development mode.
Open http://localhost:5000 to view it in the browser.

## Testing
For testing purpose, I have included Restful Apis collection in Test folder.

# 🏥 Patient Medical Record (PMR) Database System

A RESTful Patient Medical Record (PMR) Database System System developed using **Node.js**, **Express.js**, and **MySQL** for managing digital healthcare records. The system provides complete CRUD (Create, Read, Update, Delete) functionality for patients, medical histories, diagnostic reports, medication records, and user management.

---

## 📌 Project Overview

The Patient Medical Record (PMR) Database System is designed to replace traditional paper-based medical records with a secure digital solution. It enables healthcare professionals to efficiently store, retrieve, update, and manage patient information through REST APIs.

The application follows a relational database architecture and exposes backend APIs that can be tested using Postman.

---

## ✨ Features

- Patient Management
- Medical History Management
- Diagnostic Report Management
- Medication Usage Management
- User Management
- RESTful API Architecture
- Complete CRUD Operations
- MySQL Relational Database
- API Testing using Postman

---

# 🛠 Technology Stack

| Technology | Purpose |
|------------|---------|
| Node.js | Backend Runtime |
| Express.js | REST API Development |
| MySQL | Relational Database |
| Postman | API Testing |
| Visual Studio Code | Development Environment |
| Git | Version Control |
| GitHub | Source Code Hosting |

---

# 📂 Project Structure

```
PMR-System/
│
├── config/
├── controllers/
├── models/
├── routes/
├── middleware/
├── migrations/
├── app.js
├── server.js
├── package.json
└── README.md
```

---

# 🗄 Database Schema

The project uses a relational MySQL database consisting of the following tables:

- User
- Patients
- Patient History
- Diagnostic Report
- Encounter
- Medication Usage
- UserPatients

---

# 📊 Database Relationship Diagram

![Database Schema](images/database-schema.png)

---

# 🧩 Entity Relationship (ER) Diagram

![ER Diagram](images/er-diagram.png)

---

# ⚙ Development Environment

## Visual Studio Code

Used for writing, debugging, and maintaining the backend application.

![VS Code](images/vscode.png)

---

## MySQL Database

Database containing all EMR tables.

![MySQL Tables](images/mysql-tables.png)

---

## Sample Database Records

### Users

![Users Table](images/mysql-users.png)

### Diagnostic Reports

![Diagnostic Report](images/mysql-diagnostic-report.png)

### Encounter Records

![Encounter](images/mysql-encounter.png)

### Patients Table

![Patients](images/mysql-patients.png)

---

# 🔗 REST API

The backend exposes RESTful APIs for managing all system resources.

## Patient APIs

- Add Patient
- Get All Patients
- Get Patient by ID
- Update Patient
- Delete Patient

---

## User APIs

- Add User
- Get All Users
- Get User by ID
- Update User
- Delete User

---

## Encounter APIs

- Add Encounter
- Get Encounter
- Update Encounter
- Delete Encounter

---

## Medication APIs

- Add Medication
- Get Medication
- Update Medication
- Delete Medication

---

# 🧪 API Testing

The APIs were tested using **Postman**.

---

## Read Operation

![Read API](images/postman-read.png)

---

## Create Operation

![Create API](images/postman-create.png)

---

## Delete Operation

![Delete API](images/postman-delete.png)

---

## Update Operation

![Update API](images/postman-update.png)

---

# CRUD Operations

| Operation | Description |
|-----------|-------------|
| Create | Add new records to the database |
| Read | Retrieve existing records |
| Update | Modify existing records |
| Delete | Remove records from the database |

---

# 📈 Advantages

- Digital medical record management
- Efficient data retrieval
- Secure relational database
- Easy API integration
- Scalable backend architecture
- Organized database schema
- RESTful design
- Easy maintenance

---

# Future Improvements

- JWT Authentication
- Role-based Authorization
- File Uploads (Medical Reports)
- Appointment Scheduling
- Doctor Dashboard
- Patient Dashboard
- Email Notifications
- Docker Deployment
- Cloud Hosting
- Swagger API Documentation

---

# Installation

## Clone Repository

```bash
git clone https://github.com/NupoorMahajan/Patient-Medical-Record-PMR-Database-System.git
```

## Install Dependencies

```bash
npm install
```

## Configure Database

Create a MySQL database and update your database configuration.

## Run Server

```bash
npm start
```

Server runs on

```
http://localhost:5000
```

---

# API Testing

Use **Postman** to test all endpoints.

Example:

```
GET /patients

POST /patients

PUT /patients/:id

DELETE /patients/:id
```

---

# Author

**Nupoor Atul Mahajan**

B.Tech Computer Science and Engineering

Vellore Institute of Technology

---

# License

This project is developed for educational purposes.
