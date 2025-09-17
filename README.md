# 🔑 Secrets App  

A full-stack secrets-sharing app with **authentication & authorization**.  
Built using **Node.js, Express, PostgreSQL, Passport.js (local & Google OAuth), bcrypt, and sessions**.  

---

## 🚀 Features
- Register & login with email/password (securely hashed with bcrypt)  
- Login with Google OAuth 2.0  
- Session-based authentication with Passport.js  
- Store and share secrets (linked to users)  
- PostgreSQL as persistent storage  

---

## 🛠 Tech Stack
- **Backend:** Node.js, Express.js  
- **Database:** PostgreSQL  
- **Auth:** Passport.js (Local + Google OAuth 2.0)  
- **Security:** bcrypt, express-session, dotenv  
- **Templating:** EJS  

---

## ⚙️ Setup Instructions  

### 1. Clone Repository
```bash
git clone https://github.com/yourusername/secrets-app-auth.git
cd secrets-app-auth


### 2. Install Dependencies
npm install

### 3. Setup Database

In PostgreSQL:

CREATE DATABASE secretsdb;

\c secretsdb

CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255),
  secret TEXT
);

4. Configure Environment Variables

Create a .env file (copy from .env.example):

SESSION_SECRET=your_session_secret
PG_USER=your_postgres_username
PG_HOST=localhost
PG_DATABASE=secretsdb
PG_PASSWORD=your_postgres_password
PG_PORT=5432
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

5. Run Application
node index.js


Visit 👉 http://localhost:3000
