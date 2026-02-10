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


## 📁 Project Structure

```
fullstack-auth-app/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   └── Task.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── user.js
│   │   └── tasks.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── validation.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── ProtectedRoute.jsx
│   │   │   └── TaskModal.jsx
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Profile.jsx
│   │   │   └── NotFound.jsx
│   │   ├── utils/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── public/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── .env.example
│
├── README.md
└── POSTMAN_COLLECTION.json
```

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Comes with Node.js
- **MongoDB** (v5 or higher) - [Download](https://www.mongodb.com/try/download/community)
  - Or use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (free tier available)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/fullstack-auth-app.git
cd fullstack-auth-app
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create .env file from example
cp .env.example .env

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

#### Toggle Task Status
```
PATCH /api/tasks/:id/toggle
Authorization: Bearer <token>
```

### Postman Collection

Import `POSTMAN_COLLECTION.json` into Postman for easy API testing.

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

### Production Scaling Recommendations

1. **Backend Scaling**
   - **Load Balancing**: Use Nginx or AWS ALB to distribute traffic
   - **Horizontal Scaling**: Deploy multiple Node.js instances
   - **Caching**: Implement Redis for session storage and caching
   - **CDN**: Use CloudFlare or AWS CloudFront for static assets

2. **Database Scaling**
   - **MongoDB Atlas**: Managed scaling and backups
   - **Replication**: Set up replica sets for high availability
   - **Sharding**: Implement sharding for large datasets
   - **Connection Pooling**: Optimize database connections

3. **Frontend Scaling**
   - **Code Splitting**: Implement lazy loading for routes
   - **Bundle Optimization**: Minimize JavaScript bundles
   - **Static Hosting**: Deploy to Vercel, Netlify, or AWS S3
   - **Service Workers**: Implement PWA for offline support

4. **Monitoring & Performance**
   - **Application Monitoring**: Use New Relic, DataDog, or PM2
   - **Error Tracking**: Implement Sentry for error reporting
   - **Analytics**: Add Google Analytics or Mixpanel
   - **Performance Metrics**: Monitor API response times

5. **DevOps**
   - **CI/CD Pipeline**: GitHub Actions, Jenkins, or CircleCI
   - **Containerization**: Docker for consistent deployments
   - **Orchestration**: Kubernetes for managing containers
   - **Environment Management**: Separate dev, staging, production

6. **Security Enhancements**
   - **HTTPS**: SSL/TLS certificates (Let's Encrypt)
   - **API Gateway**: AWS API Gateway for additional security
   - **WAF**: Web Application Firewall for DDoS protection
   - **Secrets Management**: AWS Secrets Manager or HashiCorp Vault

### Microservices Architecture (Future)

For large-scale applications, consider:
- Separate authentication service
- Task management service
- Notification service
- File upload service
- API Gateway for service orchestration

## 🤝 Contributing

This project was created as an assignment. For questions or issues:

1. Check existing documentation
2. Review code comments
3. Test locally before reporting issues

## 📄 License

This project is created for educational purposes as part of a Frontend Developer Internship assignment.

## 👨‍💻 Author

Created as part of PrimeTrade.ai Frontend Developer Internship Assignment

---

**Note**: This is a demonstration project for a job application. All best practices for security, scalability, and code quality have been implemented to showcase professional development standards.
