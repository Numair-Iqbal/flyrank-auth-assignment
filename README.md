<div align="center">

# 🔐 FlyRank Auth Assignment

**Secure User Authentication System — Register, Login & Protected Routes**

![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat-square&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-black?style=flat-square)
![bcrypt](https://img.shields.io/badge/Password%20Hashing-bcrypt-blue?style=flat-square)

</div>

---

## 📖 Overview

This project implements authentication for a backend service. Users can **register** with a hashed password, **log in** to receive a **JWT (JSON Web Token)**, and access a **protected route** that only responds to authenticated users — returning proper **401** and **403** responses when access is denied.

Built as part of the **FlyRank AI Internship — Backend AI Engineering Track (Week 4)**.

---

## ✨ Features

- **User Registration** — passwords are hashed with `bcrypt` before being stored (never saved in plain text)
- **User Login** — verifies credentials and issues a signed JWT, valid for 1 hour
- **Protected Route** (`/profile`) — only responds to requests carrying a valid token
- **Input Validation** — rejects requests with missing email/password
- **Error Handling** — all routes wrapped in `try/catch` to avoid server crashes
- **Honest status codes**:
  - `401 Unauthorized` → no token provided
  - `403 Forbidden` → token present but invalid or expired

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| Password Hashing | bcrypt |
| Authentication | JSON Web Tokens (jsonwebtoken) |
| Config Management | dotenv |

---

## 📂 Project Structure

```
auth-project/
├── server.js           # Routes, middleware, and server logic
├── package.json         # Project metadata & dependencies
├── package-lock.json     # Dependency lock file
├── .gitignore           # Excludes node_modules and .env
└── .env                 # Environment variables (not committed)
```

---

## ⚙️ Setup & Installation

**1. Clone the repository**
```bash
git clone https://github.com/Numair-Iqbal/flyrank-auth-assignment.git
cd flyrank-auth-assignment
```

**2. Install dependencies**
```bash
npm install
```

**3. Create a `.env` file** in the root directory:
```env
JWT_SECRET=your_secret_key_here
```

**4. Start the server**
```bash
node server.js
```
Server runs at:
```
http://localhost:3000
```

---

## 🔌 API Endpoints

### `POST /register`
Registers a new user.

**Body**
```json
{
  "email": "numair@gmail.com",
  "password": "123456"
}
```

**Response — `201 Created`**
```json
{ "message": "User registered successfully" }
```

---

### `POST /login`
Authenticates a user and returns a JWT.

**Body**
```json
{
  "email": "numair@gmail.com",
  "password": "123456"
}
```

**Response — `200 OK`**
```json
{ "token": "eyJhbGciOiJIUzI1NiIs..." }
```

---

### `GET /profile` (Protected)
Returns data only for authenticated users.

**Header required**
```
Authorization: Bearer <token>
```

**Response — `200 OK`**
```json
{ "message": "Welcome numair@gmail.com, this is protected data" }
```

| Case | Status | Response |
|---|---|---|
| No token sent | `401` | `{ "message": "Login required — no token provided" }` |
| Invalid/expired token | `403` | `{ "message": "Invalid or expired token" }` |

---

## 📸 API Testing Screenshots

All endpoints were tested using Postman. Screenshots below confirm each response.

<table>
<tr>
<td width="50%" valign="top">

### ✅ Register — Success
**`POST /register`** → Status `201 Created`

A new user is registered with the password hashed via `bcrypt` before being stored.

<img src="screenshots/register-success.png" alt="Register Success" width="100%">

</td>
<td width="50%" valign="top">

### ✅ Login — Success
**`POST /login`** → Status `200 OK`

Valid credentials return a signed JWT, used to authenticate future requests.

<img src="screenshots/login-success.png" alt="Login Success" width="100%">

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔓 Protected Route — Authorized
**`GET /profile`** → Status `200 OK`

Request sent with a valid `Authorization: Bearer <token>` header returns the protected data.

<img src="screenshots/profile-authorized.png" alt="Profile Authorized" width="100%">

</td>
<td width="50%" valign="top">

### 🔒 Protected Route — Unauthorized
**`GET /profile`** → Status `401 Unauthorized`

Request sent with no token is correctly rejected with an honest error message.

<img src="screenshots/profile-unauthorized.png" alt="Profile Unauthorized" width="100%">

</td>
</tr>
</table>

---

## 🧪 Testing

Endpoints were manually tested using Postman:
- Register a new user
- Login with correct credentials
- Access `/profile` with a valid token
- Access `/profile` without a token (confirms `401`)

---

## 🔒 Security Notes

- Passwords are hashed using `bcrypt` — never stored as plain text.
- JWTs expire after 1 hour.
- `.env` (containing the JWT secret) is excluded from version control via `.gitignore`.

---

## 👤 Author

**Numair Iqbal**
Backend & AI Engineering Intern @ FlyRank AI · BS Computer Science @ University of Layyah

[GitHub](https://github.com/Numair-Iqbal) · [LinkedIn](https://linkedin.com/in/numair-iqbal)
