# 🔐 Auth Service - Node.js

A secure, production-ready authentication REST API built with **Node.js**, **Express.js**, and **MongoDB**. Provides user registration and login with JWT-based session management and bcrypt password hashing.

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **User Registration** | Create accounts with unique username & email, with duplicate detection |
| **User Login** | Authenticate via email & password |
| **Password Hashing** | Bcrypt with 10 salt rounds — passwords are never stored in plaintext |
| **JWT Authentication** | Stateless session tokens with 1-hour expiry |
| **Role-Based Users** | Built-in `user` / `admin` role support in the schema |
| **Error Handling** | Try-catch wrapped controllers return clean error responses |
| **Cookie Support** | Token set as a browser cookie on login & register |

---

## 🛠️ Tech Stack

- **Runtime** — Node.js
- **Framework** — Express.js v5
- **Database** — MongoDB with Mongoose ODM
- **Security** — Bcrypt, JSON Web Tokens (JWT)
- **Middleware** — CORS, Cookie-Parser, dotenv

---

## 📂 Project Structure

```
auth/
├── server.js                  # Entry point — starts server & connects DB
├── .env                       # Environment variables (JWT_SECRET)
├── package.json
└── src/
    ├── app.js                 # Express app config & middleware
    ├── db/
    │   └── db.js              # MongoDB connection logic
    ├── models/
    │   └── user.model.js      # Mongoose User schema
    ├── controller/
    │   └── auth.controller.js # Register & Login logic
    └── routes/
        └── auth.route.js      # API route definitions
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+)
- [MongoDB](https://www.mongodb.com/) running locally or a cloud URI

### Installation

```bash
# Clone the repository
git clone https://github.com/Prash-codehub/Auth-Service-Nodejs.git
cd Auth-Service-Nodejs

# Install dependencies
npm install
```

### Configuration

Create a `.env` file in the root directory:

```env
JWT_SECRET=your_secret_key_here
```

### Run the Server

```bash
node server.js
```

The server will start on **http://localhost:3000**.

---

## 📡 API Endpoints

### Register a User

```
POST /api/auth/register
```

**Request Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securePassword123",
  "role": "user"
}
```

**Success Response (201):**
```json
{
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiIs..."
}
```

---

### Login

```
POST /api/auth/login
```

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "securePassword123"
}
```

**Success Response (200):**
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIs..."
}
```

---

## 🔒 Security Notes

- Passwords are **hashed with bcrypt** before storage — never stored in plaintext.
- JWT tokens expire after **1 hour**.
- For production, enable secure cookie flags (`httpOnly`, `secure`) to prevent XSS attacks.
- Always use **HTTPS** in production environments.

---

## 📜 License

This project is licensed under the ISC License.

---

> Built with ❤️ by [Prash-codehub](https://github.com/Prash-codehub)
