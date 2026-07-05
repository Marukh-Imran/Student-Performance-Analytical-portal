# Student Performance Analytics Portal

## Project Overview

Student Performance Analytics Portal is a backend application developed using the MERN Stack. The project allows management of student records and includes secure user authentication using JWT and bcrypt.

## Features

### Student Management
- Add Student
- View Students
- Update Student
- Delete Student

### Authentication
- User Registration
- User Login
- Password Encryption using bcrypt
- JWT Authentication
- Protected Routes
- Input Validation

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT (JSON Web Token)
- bcryptjs
- Postman
- GitHub
- VS Code

## API Endpoints

### Authentication APIs

#### Register User
POST /api/register

#### Login User
POST /api/login

---

### Student APIs

#### Get All Students
GET /api/students

#### Add Student
POST /api/students

#### Update Student
PUT /api/students/:id

#### Delete Student
DELETE /api/students/:id

---

## Project Structure

```text
backend
│
├── models
│   ├── student.js
│   └── user.js
│
├── routes
│   ├── studentRoutes.js
│   └── authRoutes.js
│
├── middleware
│   └── authMiddleware.js
│
├── server.js
│
├── API_DOCUMENTATION.md
│
├── package.json
│
└── node_modules
```

## Installation

1. Clone the repository

```bash
git clone <repository-url>
```

2. Install dependencies

```bash
npm install
```

3. Start the server

```bash
node server.js
```

## Learning Outcomes

- Backend Development with Node.js and Express.js
- MongoDB Database Integration
- REST API Development
- CRUD Operations
- Authentication and Authorization
- JWT Implementation
- Password Hashing using bcrypt
- API Testing using Postman

## Author

Marukh Imran

MERN Stack Development Intern
