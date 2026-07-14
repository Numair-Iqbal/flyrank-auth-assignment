<div align="center">

# 🔐 FlyRank Auth Assignment

### Secure User Authentication System — Register, Login & Protected Routes

[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![bcrypt](https://img.shields.io/badge/bcrypt-4B8BBE?style=for-the-badge&logo=letsencrypt&logoColor=white)](https://www.npmjs.com/package/bcrypt)

[![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)]()
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)]()
[![Track](https://img.shields.io/badge/FlyRank-Backend%20AI%20Engineering-0f9d58?style=flat-square)]()

</div>

---

## 📖 Overview

This project implements **real, production-style authentication** for a backend service. Users can **register** with a hashed password, **log in** to receive a **JWT (JSON Web Token)**, and access a **protected route** that only responds to authenticated users — with honest **401** and **403** error responses.

This assignment demonstrates the foundational concept behind every real backend system: **the server knowing who is calling it.**

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔑 **User Registration** | Passwords are never stored in plain text — hashed using `bcrypt` before saving |
| 🔓 **User Login** | Verifies credentials and issues a signed **JWT** valid for 1 hour |
| 🛡️ **Protected Route** | `/profile` only responds to requests carrying a valid token |
| 🚫 **Honest Error Handling** | Returns proper `401 Unauthorized` (no token) and `403 Forbidden` (invalid/expired token) |
| ✅ **Input Validation** | Rejects empty or malformed requests before processing |
| 🧯 **Error Safety** | All routes wrapped in `try/catch` to prevent server crashes |

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|---|---|
| **Runtime** | Node.js |
| **Framework** | Express.js |
| **Password Security** | bcrypt |
| **Authentication** | JSON Web Tokens (JWT) |
| **Config Management** | dotenv |
| **Testing Tool** | Postman |

</div>

---

## 📂 Project Structure

```
auth-project/
├── server.js          # Main application — routes, middleware, server logic
├── package.json        # Project metadata & dependencies
├── package-lock.json    # Dependency lock file
├── .gitignore          # Excludes node_modules & .env from version control
└── .env                # Environment variables (NOT committed — see below)
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Numair-Iqbal/flyrank-auth-assignment.git
cd flyrank-auth-assignment
```

### 2️⃣ Install dependencies
```bash
npm install
```

### 3️⃣ Configure environment variables
Create a `.env` file in the root directory:
```env
JWT_SECRET=your_secret_key_here
```

### 4️⃣ Run the server
```bash
node server.js
```
Server will start at:
```
http://localhost:3000
```

---

## 🔌 API Endpoints

### `POST /register`
Registers a new user with a hashed password.

**Request Body**
```json
{
  "email": "numair@gmail.com",
  "password": "123456"
}
```

**Success Response — `201 Created`**
```json
{ "message": "User registered successfully" }
```

---

### `POST /login`
Authenticates a user and returns a JWT.

**Request Body**
```json
{
  "email": "numair@gmail.com",
  "password": "123456"
}
```

**Success Response — `200 OK`**
```json
{ "token": "eyJhbGciOiJIUzI1NiIs..." }
```

---

### `GET /profile` 🔒 *Protected*
Returns data only for authenticated users.

**Headers**
```
Authorization: Bearer <your_token_here>
```

**Success Response — `200 OK`**
```json
{ "message": "Welcome numair@gmail.com, this is protected data" }
```

**Failure Responses**

| Scenario | Status | Response |
|---|---|---|
| No token provided | `401 Unauthorized` | `{ "message": "Login required — no token provided" }` |
| Invalid / expired token | `403 Forbidden` | `{ "message": "Invalid or expired token" }` |

---

## 🧪 Testing

All endpoints were manually tested using **Postman**, covering:

- ✅ Successful registration
- ✅ Successful login with valid credentials
- ✅ Access to `/profile` with a valid token
- ✅ Rejected access to `/profile` without a token (`401`)
- ✅ Rejected access to `/profile` with an invalid token (`403`)

---

## 🔒 Security Notes

- Passwords are **hashed with bcrypt** — plain text passwords are never stored.
- JWT tokens **expire after 1 hour** to limit exposure if leaked.
- `.env` file (containing the JWT secret) is **excluded via `.gitignore`** and never pushed to version control.

---

## 👤 Author

<div align="center">

**Numair Iqbal**
Backend & AI Engineering Intern @ FlyRank AI | BS Computer Science @ University of Layyah

[![GitHub](https://img.shields.io/badge/GitHub-Numair--Iqbal-181717?style=flat-square&logo=github)](https://github.com/Numair-Iqbal)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/numair-iqbal)

</div>

---

<div align="center">

*Built as part of the FlyRank AI Internship — Backend AI Engineering Track (Week 4)*

</div>
