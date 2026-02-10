# 🚀 Fullstack Authentication & Task Management App

A modern, scalable full-stack web application built with **React**, **Express**, and **MongoDB**. Features JWT-based authentication, complete CRUD operations, and a responsive dashboard for task management.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Security Features](#security-features)
- [Scalability Considerations](#scalability-considerations)
- [Screenshots](#screenshots)
- [Contributing](#contributing)

## ✨ Features

### Authentication
- ✅ User registration with validation
- ✅ Secure login with JWT tokens
- ✅ Password hashing using bcrypt
- ✅ Protected routes on both frontend and backend
- ✅ Token-based session management
- ✅ Automatic token refresh handling

### Task Management (CRUD)
- ✅ Create tasks with title, description, priority, and due date
- ✅ Read/view all tasks with filtering and search
- ✅ Update task details and status
- ✅ Delete tasks
- ✅ Task status tracking (pending, in-progress, completed)
- ✅ Priority levels (low, medium, high)
- ✅ Tag system for better organization
- ✅ Quick task completion toggle

### User Profile
- ✅ View user profile information
- ✅ Edit profile (name, email, bio)
- ✅ Avatar generation based on user name
- ✅ Account statistics and details

## 🛠 Tech Stack

### Frontend
- **React 18** - UI library
- **React Router DOM** - Client-side routing
- **Vite** - Fast build tool
- **TailwindCSS** - Utility-first CSS framework
- **Axios** - HTTP client

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **JSON Web Token (JWT)** - Authentication
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing


## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Comes with Node.js
- **MongoDB** (v5 or higher) - [Download](https://www.mongodb.com/try/download/community)
  - Or use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (free tier available)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/AHSAINI0405/TaskFlow.git
cd TaskFlow
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Edit .env file with your configurations
# IMPORTANT: Change JWT_SECRET to a secure random string
# Update MONGODB_URI if using MongoDB Atlas
```

### 3. Frontend Setup

```bash
cd ../frontend

# Install dependencies
npm install

# Create .env file from example


**.env Configuration:**
```env
VITE_API_URL=http://localhost:5000/api
```

## 🏃‍♂️ Running the Application

### Development Mode

**Option 1: Run Frontend and Backend Separately**

Terminal 1 (Backend):
```bash
cd backend
npm run dev
```
Backend will run on http://localhost:5000

Terminal 2 (Frontend):
```bash
cd frontend
npm run dev
```
Frontend will run on http://localhost:3000

**Option 2: Production Mode**

Backend:
```bash
cd backend
npm start
```

Frontend:
```bash
cd frontend
npm run build
npm run preview
```

### Default Access

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000/api


### Test Credentials

You can create a new account or use test credentials:
- Email: test@example.com
- Password: Test123!

## 📖 API Documentation

### Authentication Endpoints

#### Register User
```
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

#### Login User
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

#### Get Current User
```
GET /api/auth/me
Authorization: Bearer <token>
```

#### Logout
```
POST /api/auth/logout
Authorization: Bearer <token>
```

### User Endpoints

#### Get Profile
```
GET /api/users/profile
Authorization: Bearer <token>
```

#### Update Profile
```
PUT /api/users/profile
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "John Updated",
  "email": "john.updated@example.com",
  "bio": "My updated bio"
}
```

#### Get User Statistics
```
GET /api/users/stats
Authorization: Bearer <token>
```

### Task Endpoints

#### Get All Tasks (with filters)
```
GET /api/tasks?status=pending&priority=high&search=query&page=1&limit=10
Authorization: Bearer <token>
```

#### Get Single Task
```
GET /api/tasks/:id
Authorization: Bearer <token>
```

#### Create Task
```
POST /api/tasks
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Complete project",
  "description": "Finish the fullstack app",
  "status": "pending",
  "priority": "high",
  "dueDate": "2024-12-31",
  "tags": ["work", "urgent"]
}
```

#### Update Task
```
PUT /api/tasks/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Updated title",
  "status": "completed"
}
```

#### Delete Task
```
DELETE /api/tasks/:id
Authorization: Bearer <token>
```

## 🔒 Security Features

### Implemented Security Measures

1. **Password Security**
   - Passwords hashed using bcrypt (10 salt rounds)
   - Minimum password requirements enforced
   - Password never returned in API responses

2. **JWT Authentication**
   - Secure token generation with configurable expiry
   - Token validation on protected routes
   - Automatic token refresh handling

3. **Input Validation**
   - Server-side validation using express-validator
   - Client-side validation in React forms
   - Sanitization of user inputs

4. **HTTP Security**
   - Helmet.js for security headers
   - CORS configuration for allowed origins
   - Rate limiting to prevent abuse

5. **Database Security**
   - Mongoose schema validation
   - Protection against NoSQL injection
   - Indexed fields for performance

6. **Error Handling**
   - Consistent error response format
   - No sensitive information in error messages
   - Proper HTTP status codes

## 📈 Scalability Considerations

### Current Architecture

The application is designed with scalability in mind:

1. **Modular Code Structure**
   - Separation of concerns (routes, controllers, models)
   - Reusable components and utilities
   - Clean code practices

2. **Database**
   - MongoDB for horizontal scalability
   - Indexed fields for query optimization
   - Schema design for efficient queries

3. **API Design**
   - RESTful API conventions
   - Pagination for large datasets
   - Filtering and search capabilities