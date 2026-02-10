# Frontend - Fullstack Auth App

Modern React application built with Vite and TailwindCSS for task management.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Create .env file
cp .env.example .env
# Edit .env with your API URL

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
frontend/
├── src/
│   ├── components/       # Reusable components
│   │   ├── Navbar.jsx
│   │   ├── ProtectedRoute.jsx
│   │   └── TaskModal.jsx
│   ├── context/         # React Context
│   │   └── AuthContext.jsx
│   ├── pages/           # Page components
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Profile.jsx
│   │   └── NotFound.jsx
│   ├── utils/           # Utility functions
│   │   └── api.js
│   ├── App.jsx          # Main app component
│   ├── main.jsx         # Entry point
│   └── index.css        # Global styles
├── public/              # Static assets
├── index.html           # HTML template
├── package.json         # Dependencies
├── vite.config.js       # Vite configuration
└── tailwind.config.js   # Tailwind configuration
```

## 🎨 Features

- Modern UI with TailwindCSS
- Fully responsive design
- Client-side routing with React Router
- JWT authentication with Context API
- Toast notifications
- Protected routes
- Search and filter functionality
- Task CRUD operations
- User profile management

## 🔧 Configuration

### Environment Variables

```env
VITE_API_URL=http://localhost:5000/api
```

### Vite Configuration

The app uses Vite for fast development and optimized builds:
- Hot Module Replacement (HMR)
- Optimized production builds
- Proxy configuration for API requests

### TailwindCSS

Custom theme configuration with:
- Primary color palette
- Custom animations
- Utility classes for buttons and forms

## 📦 Dependencies

### Core
- `react` - UI library
- `react-dom` - React DOM
- `react-router-dom` - Routing
- `vite` - Build tool

### UI/UX
- `tailwindcss` - Utility-first CSS
- `lucide-react` - Icon library
- `react-hot-toast` - Toast notifications
- `date-fns` - Date formatting

### HTTP
- `axios` - HTTP client with interceptors

## 🎯 Available Scripts

```bash
# Development server with HMR
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

## 🚀 Deployment

### Vercel (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Netlify
1. Connect GitHub repository
2. Build command: `npm run build`
3. Publish directory: `dist`
4. Add environment variables

### Manual Build
```bash
npm run build
# Upload the 'dist' folder to your hosting provider
```

## 🎨 Customization

### Colors
Edit `tailwind.config.js` to change the primary color:

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        // Your custom colors
      }
    }
  }
}
```

### Components
All components are in `src/components/` and can be easily customized.

## 📝 Code Organization

### Context API
- `AuthContext` - Manages authentication state globally
- Provides login, logout, register functions
- Handles token storage and user state

### Protected Routes
- `ProtectedRoute` component wraps authenticated pages
- Redirects to login if not authenticated
- Shows loading state during auth check

### API Integration
- `api.js` utility configures axios
- Automatic JWT token injection
- Error handling and 401 redirect

## 🧪 Testing

```bash
# Run tests (when implemented)
npm test
```

## 📱 Responsive Design

The app is fully responsive with breakpoints:
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## 🔒 Security

- JWT tokens stored in localStorage
- Automatic token refresh on API calls
- Protected routes with authentication check
- Input validation on forms
- Secure API communication

## 🎯 Performance

- Code splitting with React lazy loading
- Optimized Vite builds
- Minimal bundle size
- Fast page transitions
- Efficient re-renders

## 📝 Notes

- Ensure backend API is running before starting
- Update VITE_API_URL in .env for production
- Clear localStorage if experiencing auth issues
- Use Chrome DevTools for debugging
