# Student Performance Analytics Portal

## MERN Stack Development Internship

---

# Task 1: Project Planning and Initial System Design

## Objective
Design the foundation of the Student Performance Analytics Portal before development begins.

## Tasks Completed

### Project Structure Planning
Designed the project structure for frontend and backend development to ensure scalability and maintainability.

### System Architecture Design
Planned the communication flow between React.js, Node.js, Express.js, and MongoDB.

### Database Planning
Designed the database structure and identified required student information fields.

### User Roles Definition
Defined the system users and their responsibilities.

### Wireframe Design
Created basic wireframes to visualize the application's interface and workflow.

### API Planning
Planned REST APIs required for student management operations.

### GitHub Repository Initialization
Created and organized the GitHub repository for project version control.

---

## Database Schema Draft

### Student Collection

| Field | Type |
|---------|---------|
| name | String |
| email | String |
| rollNumber | String |
| className | String |

---

## Planned API Endpoints

| Method | Endpoint | Purpose |
|----------|------------|------------|
| POST | /students | Add Student |
| GET | /students | View Students |
| PUT | /students/:id | Update Student |
| DELETE | /students/:id | Delete Student |

---

# Task 2: Backend Foundation and Database Setup

## Objective
Convert the system design into a working backend environment.

---

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman
- VS Code
- GitHub

---

## Tasks Completed

### Node.js Project Setup
Initialized the backend project using npm and configured the development environment.

### Express Server Configuration
Installed and configured Express.js to create the backend server.

### MongoDB Database Setup
Created the MongoDB database named **studentDB** and connected it with the backend using Mongoose.

### Student Schema Design
Created a Student Model with the following fields:

- name
- email
- rollNumber
- className

### CRUD REST API Development

#### Create Student
POST /api/students

#### Get Students
GET /api/students

#### Update Student
PUT /api/students/:id

#### Delete Student
DELETE /api/students/:id

### API Testing
Tested all CRUD APIs successfully using Postman.

### Project Structure Organization

```text
backend
│
├── models
│   └── student.js
│
├── routes
│   └── studentRoutes.js
│
├── server.js
│
├── package.json
│
└── node_modules