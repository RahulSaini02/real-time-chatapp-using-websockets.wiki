This document provides detailed information about the API endpoints for the chat application, including authentication, user management, chat handling, and messaging.

---

## **Authentication APIs**
These APIs handle user registration, login, and JWT validation.

### **1. Register User**
- **Endpoint:** `POST /api/auth/register`
- **Description:** Registers a new user in the system.
- **Request Headers:**
  - `Content-Type: application/json`
- **Request Body:**
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "password": "securepassword"
  }
- **Response Body:**
  ```json
  {
    "message": "User registered successfully"
  }
- **Errors:**
  - 400 Bad Request—Missing or invalid fields.
  - 409 Conflict—Email already exists.

### **2. Login User**
- **Endpoint:** `POST /api/auth/login`
- **Description:** Authenticates a user and returns a JWT token.
- **Request Headers:**
  - `Content-Type: application/json`
- **Request Body:**
  ```json
  {
    "email": "john@example.com",
    "password": "securepassword"
  }
- **Response Body:**
  ```json
  {
    "message": "Login successful",
    "token": "jwt-token"
  }
- **Errors:**
  - 401 Unauthorized—Invalid credentials.

### **3. Validate JWT**
- **Endpoint:** `POST /api/auth/validate`
- **Description:** Validates the provided JWT token.
- **Request Headers:**
  - `Content-Type: application/json`
  - Authorization: Bearer <token>
- **Request Body:**
  ```json
  {
    "token": "jwt-token"
  }
- **Response Body:**
  ```json
  {
    "data": {
        "admin": true,
        "email": "john@example.com",
        "exp": 1743278613,
        "iat": 1743275013
    },
    "message": "Authorized"
  }
- **Errors:**
  - 401 Unauthorized—Invalid or expired token.

### **4. User APIs**
- **Endpoint:**
   - `GET /api/users`
   - `GET /api/users?email=<email>`
   - `GET /api/users/<id>`
- **Description:** Retrieves a list of all users, user by email, user by user_id.
- **Response Body:**
  ```json
   {
     [
       {
         "user_id": "123e4567-e89b-12d3-a456-426614174000",
         "name": "John Doe",
         "email": "john@example.com",
         "profile_pic": "john.jpg"
       }
     ],
    "message": "List of users"
  }
- **Errors:**
  - 404 No users found.
  - 500 Internal server error.

### **5. Chat APIs**
- **Endpoint:**
   - `GET /api/chats/new`
- **Description:** Creates a new chat between users.
- **Request Body:**
  ```json
   {
      "is_group": false,
      "sender_user_id": "123e4567-e89b-12d3-a456-426614174000",
      "recipient_user_id": "987e6543-e21b-45c3-b321-123456789abc"
   }  
- **Response Body:**
  ```json
   {
      "message": "New chat created successfully",
      "data": {
         "chat_id": "abc12345-6789-0123-4567-89abcdef0123"
       }
   }  
- **Errors:**
  - 409 Conflict - Chat already exists.