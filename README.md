# Local Passport Website

This project demonstrates a complete authentication system with Passport.js and EJS templates.

## Installation

1. Initialize the project:
```bash
npm init -y
```

2. Install required dependencies:
```bash
npm install bcryptjs@3.0.2 ejs@3.1.10 express@5.1.0 express-session@1.18.2 mongoose@8.18.2 passport@0.7.0 passport-local@1.0.0
```

Dependencies explanation:
- `bcryptjs`: Password hashing
- `ejs`: Embedded JavaScript templating
- `express`: Web application framework
- `express-session`: Session middleware for Express
- `mongoose`: MongoDB object modeling tool
- `passport`: Authentication middleware for Node.js
- `passport-local`: Username and password authentication strategy for Passport

## Testing with Browser and Postman

### 1. Start the Server

```bash
npm start
```

### 2. Browser Testing

1. Registration:
   - Visit: `http://localhost:3000/register`
   - Fill the registration form
   - Submit and verify redirect

2. Login:
   - Visit: `http://localhost:3000/login`
   - Enter credentials
   - Verify successful login

3. Profile:
   - Access: `http://localhost:3000/profile`
   - Verify user information displayed
   - Test protected route access

4. Logout:
   - Click logout button
   - Verify session ended
   - Check redirect to login

### 3. Postman API Testing

1. Registration API:
   ```http
   POST http://localhost:3000/auth/register
   Content-Type: application/json

   {
     "username": "testuser",
     "password": "password123"
   }
   ```

2. Login API:
   ```http
   POST http://localhost:3000/auth/login
   Content-Type: application/json

   {
     "username": "testuser",
     "password": "password123"
   }
   ```

## MongoDB Verification

### Users Collection
```javascript
{
  "_id": ObjectId(),
  "username": "testuser",
  "password": "hashed_password"
}
```

## Testing Screenshots

See `/public/results` folder:
- `check-register-user-in-mongodb-users.png`: Registration verification
- `login.png`: Login page
- `logout.png`: Logout action
- `post-request-auth-register.png`: API registration
- `view-profile-after-login.png`: Profile page

## Views (EJS Templates)

- `login.ejs`: Login form
- `register.ejs`: Registration form
- `profile.ejs`: User profile page

## Security Features

- Passport.js authentication
- Session management
- Password hashing
- CSRF protection
- Protected routes
- Form validation

## Testing Flow

1. Register New User:
   - Fill registration form
   - Verify in MongoDB
   - Check redirect

2. Login:
   - Enter credentials
   - Verify session creation
   - Check profile access

3. Profile Access:
   - Verify authentication
   - Check user data display
   - Test unauthorized access

4. Logout:
   - Click logout
   - Verify session removal
   - Check redirects

## Error Handling

- Form validation errors
- Authentication failures
- Session timeouts
- Database errors

## Additional Notes

- Uses EJS templating
- Session-based auth
- MongoDB session store
- Flash messages for errors
- Responsive design