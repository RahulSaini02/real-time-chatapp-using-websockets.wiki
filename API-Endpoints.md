### Authentication
* POST `/api/auth/register` → Register user
* POST `/api/auth/login` → Login user
* POST `/api/auth/validate` → Validate JWT

### Users APIs
* GET `/api/users` → Get user's
* GET `/api/users?email=<email>` → Get user by email
* GET `/api/users/<id>` → Get user by email

### Chat APIs
* POST `/api/chat/new` → Create a chat
* GET `/api/chat/list` → Get user's chats

### Message APIs
* POST `/api/message/send` → Send message
* GET `/api/message/history?chat_id=<id>` → Get chat history