# Project Overview

This chat application is a real-time messaging platform built using Next.js for the frontend and Flask for the backend, with WebSocket support for instant communication. It allows users to create accounts, chat one-on-one or in groups, and manage conversations efficiently.

# Architecture
The application follows a client-server model with WebSockets for real-time messaging.

![image](https://github.com/user-attachments/assets/e1734cc5-a1a9-421c-9f62-a92c4444463d)

## Tech Stack:
* Frontend: Next.js (React framework)
* Backend: Flask (Python) with REST API and WebSockets
* Database: PostgreSQL (via SQLAlchemy ORM)
* Authentication: JWT-based authentication
* Real-time Communication: WebSockets using Flask-SocketIO

## Components
### Frontend:
* `RegisterForm.js` - Handles user registration
* `LoginForm.js` - Handles authentication
* `ChatPage.js` - Displays chat messages
* `WebSocketHandler.js` - Manages real-time communication

Backend:
* `auth/routes.py` - Handles authentication
* `user/routes.py` - Handles user routes.
* `chat/routes.py` - Manages chat creation and retrieval
* `socket.py` - Implements WebSocket events

WebSocket Functionality
* `connect` - Establishes a connection
* `message` - Listens and broadcasts messages
* `disconnect` - Closes the connection

Authentication & Security
* Uses JWT for user authentication
* Passwords hashed using bcrypt
* Secure HTTP-only cookies for session management

CI/CD Pipeline
* GitHub Actions for automated testing and deployment
* AWS deployment setup with S3 and EC2