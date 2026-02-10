# Backend API - Fullstack Auth App

REST API built with Node.js, Express, and MongoDB for authentication and task management.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Create .env file
cp .env.example .env
# Edit .env with your configurations

# Start development server
npm run dev

# Start production server
npm start
```

## 📁 Project Structure

```
backend/
├── models/           # Mongoose schemas
│   ├── User.js      # User model
│   └── Task.js      # Task model
├── routes/          # Express routes
│   ├── auth.js      # Authentication routes
│   ├── user.js      # User profile routes
│   └── tasks.js     # Task CRUD routes
├── middleware/      # Custom middleware
│   ├── auth.js      # JWT authentication
│   └── validation.js # Input validation
├── server.js        # Express app setup
├── package.json     # Dependencies
└── .env.example     # Environment variables template
```

## 🔑 Environment Variables

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/fullstack-auth-app
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d
CLIENT_URL=http://localhost:3000
```

## 📚 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)
- `POST /api/auth/logout` - Logout user (protected)

### User Profile
- `GET /api/users/profile` - Get user profile (protected)
- `PUT /api/users/profile` - Update user profile (protected)
- `GET /api/users/stats` - Get user statistics (protected)

### Tasks
- `GET /api/tasks` - Get all tasks with filters (protected)
- `GET /api/tasks/:id` - Get single task (protected)
- `POST /api/tasks` - Create new task (protected)
- `PUT /api/tasks/:id` - Update task (protected)
- `DELETE /api/tasks/:id` - Delete task (protected)
- `PATCH /api/tasks/:id/toggle` - Toggle task status (protected)

## 🔒 Security Features

- Password hashing with bcrypt
- JWT-based authentication
- Input validation with express-validator
- Rate limiting
- Helmet.js security headers
- CORS configuration
- MongoDB injection prevention

## 📦 Dependencies

- `express` - Web framework
- `mongoose` - MongoDB ODM
- `bcryptjs` - Password hashing
- `jsonwebtoken` - JWT authentication
- `dotenv` - Environment variables
- `cors` - Cross-origin resource sharing
- `express-validator` - Input validation
- `helmet` - Security headers
- `express-rate-limit` - Rate limiting

## 🧪 Testing

```bash
# Run tests (when implemented)
npm test
```

## 🚀 Deployment

### Railway
```bash
# Install Railway CLI
npm install -g @railway/cli

# Login to Railway
railway login

# Deploy
railway up
```

### Render
1. Connect your GitHub repository
2. Select "New Web Service"
3. Configure environment variables
4. Deploy

## 📝 Notes

- Ensure MongoDB is running before starting the server
- Change JWT_SECRET to a secure random string in production
- Use MongoDB Atlas for production database
- Implement rate limiting for production
- Add proper error logging (Sentry, etc.)
