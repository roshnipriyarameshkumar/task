# Backend2 - Node.js Server with RBAC

A Node.js Express server with Role-Based Access Control (RBAC), JWT authentication, and user management.

## Features

- ✅ JWT Authentication
- ✅ Role-Based Access Control (RBAC)
- ✅ User Management
- ✅ Soft Delete (User Deactivation)
- ✅ MongoDB Integration
- ✅ RESTful API

## Project Structure

```
Backend2/
├── controller/
│   ├── adminController.js
│   └── userController.js
├── middleware/
│   ├── auth.js
│   └── rbac.js
├── models/
│   ├── role.js
│   └── user.js
├── repository/
│   └── userRepository.js
├── routes/
│   ├── adminRoutes.js
│   ├── userRoutes.js
│   └── index.js
├── .env
├── .gitignore
├── package.json
└── server.js
```

## Installation

1. Install dependencies:
```bash
npm install
```

2. Configure environment variables in `.env`:
```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/backend2
JWT_SECRET=your_jwt_secret_key_here_change_in_production
JWT_EXPIRES_IN=7d
```

3. Make sure MongoDB is running on your system

## Running the Server

Development mode (with nodemon):
```bash
npm run dev
```

Production mode:
```bash
npm start
```

## API Endpoints

### User Routes (`/api/users`)

- `POST /api/users/register` - Register a new user
- `POST /api/users/login` - Login user
- `GET /api/users/profile` - Get user profile (Protected)

### Admin Routes (`/api/admin`)

- `GET /api/admin/users` - Get all users (Requires `VIEW_USERS` permission)
- `DELETE /api/admin/users/:id` - Soft delete user (Requires `DELETE_USER` permission)

## Setting Up Roles

Before using the admin endpoints, you need to create roles with permissions in MongoDB:

```javascript
// Example: Creating admin role with permissions
db.roles.insertOne({
  name: "admin",
  permissions: ["VIEW_USERS", "DELETE_USER", "EDIT_USER"],
  createdAt: new Date(),
  updatedAt: new Date()
});

// Example: Creating user role
db.roles.insertOne({
  name: "user",
  permissions: [],
  createdAt: new Date(),
  updatedAt: new Date()
});
```

## Authentication

All protected routes require a JWT token in the Authorization header:

```
Authorization: Bearer <your_jwt_token>
```

## Default User Roles

- `user` - Standard user role (default)
- `admin` - Administrator with elevated permissions
- `superadmin` - Can manage all users including admins

## Technologies Used

- Node.js
- Express.js
- MongoDB with Mongoose
- JWT (jsonwebtoken)
- bcryptjs for password hashing
- dotenv for environment variables
- CORS enabled

## License

ISC
