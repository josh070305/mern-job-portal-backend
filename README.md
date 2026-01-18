# MERN Job Portal – Backend

A full-stack **Job Portal Application (Backend)** built using the **MERN stack**.  
This backend handles authentication, user management, job posting, and secure API access using JWT.

---

## 🚀 Features

- User Registration & Login (JWT Authentication)
- Role-based access (Admin / Recruiter / Job Seeker)
- Job Posting & Job Listing APIs
- MongoDB Atlas Integration
- Secure password hashing using bcrypt
- RESTful API architecture
- Environment variable support using dotenv

---

## 🛠 Tech Stack

- **Node.js**
- **Express.js**
- **MongoDB (Atlas)**
- **Mongoose**
- **JWT (JSON Web Token)**
- **bcrypt**
- **dotenv**
- **Nodemon**

---

## 📁 Project Structure

backend/
├── config/ # Database connection
├── controllers/ # Business logic
├── models/ # MongoDB schemas
├── routes/ # API routes
├── server.js # Application entry point
├── package.json
├── .gitignore
└── README.md

---

## ⚙️ Environment Variables

Create a `.env` file inside the backend folder:

> `.env` is not pushed to GitHub for security reasons.

> ⚠️ `.env` is ignored in GitHub for security reasons.

---

## ▶️ How to Run Locally

1. Clone the repository
```bash
git clone https://github.com/your-username/mern-job-portal-backend.git


---

## ▶️ How to Run the Project

1. Install dependencies
```bash
npm install

Start the server

npm run dev

Server will run on:

http://localhost:5000

API Endpoints
Authentication

POST /api/auth/register – Register user

POST /api/auth/login – Login user

Jobs

POST /api/jobs/create – Create job

GET /api/jobs – Get all jobs

API Testing

APIs tested using Postman

Protected routes require JWT token in header:

Authorization: Bearer <token>

👩‍💻 Author

Joshna Senthil




