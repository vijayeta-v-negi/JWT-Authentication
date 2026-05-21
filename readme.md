

# JWT Authentication API

A Node.js REST API implementing user authentication with JWT Bearer tokens.

## Tech Stack

- Node.js & Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing

## Setup

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install

POST : http://localhost:5000/api/auth/register
req: {
  "username": "abc",
  "email": "abc@gmail.com",
  "password": "123456"
}


res: 
 "success": true,
    "message": "User registered successfully.",
    "data": {
        "id": "6a0e90fd84dc31d4b451e29c",
        "username": "abc",
        "email": "abc@gmail.com"
    }

Post http://localhost:5000/api/auth/login
req:
{
  "email": "abc@gmail.com",
  "password": "123456"
}


GET http://localhost:5000/api/auth/me
req
{
   "email": "abc@gmail.com",
  "password": "123456"
}
Add bearer token in authorization tab