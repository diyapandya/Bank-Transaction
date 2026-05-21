# Backend Ledger – Secure Banking & Transaction Management System

## 📌 Overview

Backend Ledger is a secure and scalable backend banking system built using **Node.js, Express.js, MongoDB, and JWT Authentication**.  
The project simulates how real-world digital banking and transaction systems work by implementing secure authentication, account management, transaction handling, ledger tracking, and email notifications.

This project currently focuses entirely on the **backend architecture and APIs**.  
Frontend integration will be added in future updates.

---

# 🛠 Tech Stack

## Backend

- Node.js
- Express.js

## Database

- MongoDB Atlas
- Mongoose

## Authentication & Security

- JWT (JSON Web Tokens)
- Bcrypt Password Hashing
- Cookie Parser
- Auth Middleware

## Banking System

- Ledger System
- Transaction Tracking
- Idempotency Validation

## Email Service

- Nodemailer

## Logging & Utilities

- Morgan Logger
- dotenv

---

# 📌 Features

## 🔐 Authentication System

✅ User Registration  
✅ User Login  
✅ JWT Authentication  
✅ Secure Password Hashing using Bcrypt  
✅ Protected Routes using Middleware  
✅ Cookie-based Authentication  
✅ Logout API  
✅ Blacklist Token System

---

## 🏦 Banking & Ledger System

✅ Account Creation & Management  
✅ Transaction Processing System  
✅ Ledger-based Balance Management  
✅ Pending Transaction State  
✅ Aggregation Pipeline for Balance Calculation  
✅ Banking Workflow Simulation  
✅ Sender Balance Validation  
✅ Account Status Checking

---

## 🔄 Transaction Security

✅ Idempotency Validation  
✅ Duplicate Transaction Prevention  
✅ Secure Transaction APIs  
✅ Session-based Security

---

## 📧 Email Notifications

✅ Registration Email Notifications  
✅ Transaction Email Alerts  
✅ Nodemailer Integration

---

## 📊 Monitoring & Logging

✅ API Request Logging using Morgan  
✅ Error Handling & Validation  
✅ Environment-based Configuration

---

# 🧠 How the System Works

## 👤 User Authentication Flow

### Registration

User registers using:

- Name / Email
- Password

### Server Process

- Validates email using Regex
- Hashes password using Bcrypt
- Stores user in MongoDB
- Generates JWT token
- Sends registration email

---

## 🔑 Login

User logs in using:

- Email
- Password

### Server Process

- Verifies credentials
- Compares hashed password
- Generates JWT token
- Stores authentication cookie

---

## 🏦 Account System

Each authenticated user can:

- Create bank accounts
- Access account details
- View account status
- Fetch account balance

---

## 💸 Transaction System

Transactions are handled securely using:

- Transaction Model
- Ledger Model
- Pending Transaction States

### Transaction Flow

1. Validate sender account
2. Check balance using ledger aggregation
3. Create pending transaction
4. Update ledger entries
5. Send email notification
6. Complete transaction

---

## 🔄 Idempotency Validation

To prevent duplicate transactions:

- Unique transaction identifiers are validated
- Duplicate API requests are blocked

This mimics real-world banking security systems.

---

# 📁 Project Structure

```bash
src/
│
├── app.js                    # Express app configuration
├── server.js                 # Server initialization
│
├── config/                   # Database & environment configuration
├── controllers/              # Business logic
├── models/                   # Mongoose models
├── routes/                   # API routes
├── middlewares/              # Authentication middleware
├── utils/                    # Utility/helper functions
├── services/                 # Email & transaction services
└── validators/               # Request validations
```

---

# ⚙️ Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone <your-repository-url>
cd backend-ledger
```

---

## 2️⃣ Install Dependencies

```bash
npm install
```

---

## 3️⃣ Required Packages

```bash
npm install express mongoose bcryptjs jsonwebtoken dotenv cookie-parser nodemailer morgan
npm install nodemon --save-dev
```

---

## 4️⃣ Environment Variables (.env)

```env
PORT=5000

MONGO_URI=your_mongodb_connection

JWT_SECRET=your_jwt_secret

EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_password
```

---

## 5️⃣ Run Development Server

```bash
npm run dev
```

Make sure your `package.json` contains:

```json
"scripts": {
  "dev": "nodemon src/server.js"
}
```

---

# 🔐 Security Practices

✅ Password hashing using Bcrypt  
✅ JWT-based authentication  
✅ Protected API routes  
✅ Secure cookie handling  
✅ Blacklist token mechanism  
✅ Idempotency validation  
✅ Environment variable protection  
✅ Request validation & error handling

---

# 📡 Important APIs

## Authentication APIs

- Register User
- Login User
- Logout User

---

## Account APIs

- Create Account
- Fetch Account Details
- Check Account Status
- Get Account Balance

---

## Transaction APIs

- Create Transaction
- Validate Transaction Idempotency
- Ledger Entry Creation

---

# 📬 Email Notification System

Using Nodemailer:

- Welcome emails are sent after registration
- Transaction alerts are sent after successful transactions

---

# 📊 Logging using Morgan

Morgan tracks:

- HTTP Request Methods
- Endpoints
- Response Time
- Status Codes

Recommended mode:

```javascript
morgan("dev");
```

---

# 🚀 Deployment

The backend can be deployed using:

- Render
- Railway
- Vercel (Serverless APIs)
- AWS EC2
- DigitalOcean

MongoDB Atlas is used for cloud database hosting.

---

# 🧪 Future Improvements

## Frontend Integration

Planned frontend stack:

- React.js
- Tailwind CSS
- Axios

---

## Additional Features

🔹 Role-based authorization  
🔹 Two-factor authentication (2FA)  
🔹 Redis caching & session storage  
🔹 Real-time transaction notifications  
🔹 Rate limiting & brute-force protection  
🔹 Admin dashboard  
🔹 Banking analytics dashboard  
🔹 UPI / Payment gateway integration

---

# 🧠 What I Learned

- Backend Architecture Design
- Authentication & Authorization
- JWT Security Workflow
- Banking Transaction Systems
- Ledger-based Accounting
- MongoDB Aggregation Pipelines
- Middleware Implementation
- API Security Practices
- Nodemailer Email Services
- Session & Token Management
- Scalable REST API Development

---

# 📌 Project Status

🚧 Currently Under Development

This project currently focuses on the backend implementation.  
Frontend development and complete UI integration will be added in future updates.

---

# 👨‍💻 Author

Developed by **Diya Pandya**  
Backend Developer | MERN Stack Enthusiast | Node.js Developer
