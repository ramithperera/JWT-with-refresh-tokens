# 🔒 Secure JWT Authentication with Refresh Tokens (Node.js & Express)

This repository provides a robust and secure boilerplate for implementing token-based authentication in a Node.js API using **JSON Web Tokens (JWT)** and a **Refresh Token** strategy. It is engineered with modern security best practices, including using HTTP-only cookies to mitigate Cross-Site Scripting (XSS) attacks.

-----

## ✨ Key Features & Highlights

This implementation prioritizes security and maintainability, providing several features that go beyond a basic JWT setup:

1.  **Dual Token Strategy:** Uses a short-lived **Access Token** (for protected routes) and a long-lived **Refresh Token** (for session maintenance).
2.  **XSS Protection via HttpOnly Cookies:** The sensitive **Refresh Token** is stored in a secure, **HTTP-only cookie**. This prevents client-side JavaScript (and malicious scripts) from accessing the token, effectively mitigating most **XSS vulnerabilities**.
3.  **Database-Backed Token Revocation:** Refresh tokens are stored in the database, allowing the server to explicitly **revoke** tokens on logout, preventing them from being re-used by attackers.
4.  **Dedicated Utility Functions:** The `utils` folder is cleanly separated for functions like generating tokens and handling cookies, ensuring a modular codebase.
5.  **Secure Password Storage:** User passwords are never stored in plain text; they are hashed using **Bcrypt**.

-----

## 🛠️ Technology Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend Framework** | **Node.js** & **Express.js** | The core runtime environment and web application framework. |
| **Authentication** | **jsonwebtoken** | For signing, verifying, and decoding JWTs. |
| **Database** | **MongoDB / Mongoose** | Used for storing user credentials and the long-lived refresh tokens. |
| **Security** | **bcryptjs** | For secure one-way hashing of passwords. |
| **Utilities** | **dotenv** | To load environment variables from a `.env` file (secrets, connection strings). |
| **Utilities** | **cookie-parser** | To easily parse and set cookies in Express requests. |

-----

## 📁 Project Structure

The project follows a standard MVC-like architecture, allowing for clean separation of concerns:

```
.
├── config/              # Application and database configuration
│   └── db.js            # Mongoose/MongoDB connection setup
├── middleware/          # Express middleware functions (JWT verification)
│   └── auth.js          # Logic for protecting API routes (verifyAccessToken)
├── models/              # Mongoose Schemas/Models
│   ├── User.js          # Schema for storing user data
│   └── RefreshToken.js  # Schema for storing long-lived refresh tokens
├── routes/              # API route definitions
│   └── auth.js          # Routes for /signup, /login, /refresh, /logout
├── utils/               # Helper functions
│   └── tokenUtils.js    # Logic for generating, verifying tokens, and setting cookies
├── .env                 # Environment variables (SECRETS, PORT, MONGO_URI)
├── package.json         # Project dependencies
└── server.js            # Application entry point and server setup
```

### 🔎 Code Analysis Summary (A walk-through of the core logic)

| File/Folder | Primary Code Logic |
| :--- | :--- |
| `server.js` | Initializes the **Express app**, connects to the **MongoDB** database (`config/db.js`), registers global middleware (**`express.json()`**, **`cookieParser`**, **`dotenv`**), and defines the base routes. This is the entry point, primarily setting up the boilerplate. |
| `routes/auth.js` | Handles the authentication endpoints. On **`/login`** and **`/signup`**, it validates credentials/input, hashes the password (`bcryptjs`), generates both an **Access Token** and a **Refresh Token**, stores the Refresh Token in the database (`models/RefreshToken.js`), and sets the Refresh Token as an **HTTP-only cookie** in the response. |
| `middleware/auth.js` | Contains the `verifyAccessToken` function. This function extracts the Access Token from the **`Authorization: Bearer <token>`** header, uses `jsonwebtoken.verify()` to check its validity and expiration, and if successful, attaches the decoded `user` payload to the `req` object for the protected route handler to use. |
| `models/RefreshToken.js` | Defines the database model for Refresh Tokens. This model typically includes the token string itself, the associated `userId`, and an `expiryDate` field. This allows the server to look up and validate tokens against a physical store, enabling **revocation**. |
| `utils/tokenUtils.js` | Holds reusable functions like `generateAccessToken(user)` and `generateRefreshToken(user)`. Crucially, the refresh token generation also includes the logic to save or update the token record in the database. |

-----

## 🚀 Getting Started

### Prerequisites

  * **Node.js** (LTS version)
  * **npm** or **yarn**
  * **MongoDB** instance (local or cloud-hosted)

### Installation and Setup

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/ramithperera/JWT-with-refresh-tokens.git
    cd JWT-with-refresh-tokens
    ```

2.  **Install dependencies:**

    ```bash
    npm install
    # or yarn install
    ```

3.  **Configure environment variables:**
    Create a file named `.env` in the root directory and add your configuration variables:

    ```env
    PORT=5000
    MONGO_URI="mongodb://localhost:27017/jwt_auth_db"

    # JWT Secrets - MUST be long, random strings
    ACCESS_TOKEN_SECRET="Your_Super_Secret_Access_Key"
    REFRESH_TOKEN_SECRET="Your_Even_More_Secret_Refresh_Key"

    # Token Expiration (e.g., 15m for access, 7d for refresh)
    ACCESS_TOKEN_EXPIRY='15m'
    REFRESH_TOKEN_EXPIRY='7d'
    ```

4.  **Run the application:**

    ```bash
    # For development (using nodemon, if installed)
    npm run dev 

    # For production
    node server.js
    ```

-----

## 🌐 API Endpoints

The API is structured around standard authentication actions:

| Method | Endpoint | Description | Security Requirement |
| :--- | :--- | :--- | :--- |
| **POST** | `/auth/signup` | Register a new user account. | None |
| **POST** | `/auth/login` | Authenticate and receive both **Access** and **Refresh** tokens. | None |
| **POST** | `/auth/refresh` | Use the **Refresh Token** (from the HttpOnly cookie) to get a new **Access Token**. | Valid Refresh Token in Cookie |
| **DELETE** | `/auth/logout` | Revoke the Refresh Token and clear the HttpOnly cookie. | Valid Refresh Token in Cookie |
| **GET** | `/user/profile` | Example of a protected route. | Valid Access Token in `Authorization: Bearer` header |

### Token Refresh Flow 🔄

1.  The client's **Access Token** expires.
2.  The client requests a new one by hitting the **`/auth/refresh`** endpoint.
3.  The browser automatically sends the **Refresh Token** in the **HTTP-only cookie**.
4.  The server validates the Refresh Token against the **database**.
5.  If valid, the server issues a **new Access Token** and a **new Refresh Token**, ensuring a seamless and secure session.

-----

## 📚 References & Credits

This project's secure implementation of the JWT and Refresh Token strategy, particularly the use of HTTP-only cookies and database-backed refresh token revocation, is inspired by and based upon industry best practices, including the following excellent guide:

  * **How to Build a Secure Authentication System with JWT and Refresh Tokens** by Ramith Perera (on freeCodeCamp)
      * [https://www.freecodecamp.org/news/how-to-build-a-secure-authentication-system-with-jwt-and-refresh-tokens/](https://www.freecodecamp.org/news/how-to-build-a-secure-authentication-system-with-jwt-and-refresh-tokens/)