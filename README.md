# SkillifyX – Skill Gap & Career Insights Platform

SkillifyX is a web-based career insights platform designed to help users explore skill gaps, understand job-market trends, and access career-related insights through interactive dashboards.

## Features

- **SkillSync:** Explore skill-gap insights and job-market analytics through an interactive Power BI dashboard.
- **Startify:** Dedicated section for startup-related insights.
- **User Authentication:** User registration and login functionality.
- **Email OTP Verification:** Email-based account verification.
- **Password Recovery:** Forgot password and password reset functionality.
- **Interactive Interface:** Responsive frontend with intuitive navigation.

## Technology Stack

**Frontend**
- React
- TypeScript
- Tailwind CSS
- Vite
- React Router

**Backend**
- Node.js
- Express.js
- REST APIs

**Database**
- MongoDB
- Mongoose

**Additional Tools**
- JSON Web Tokens (JWT)
- Nodemailer
- Power BI

## Project Structure

```text
SkillifyX/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.tsx
│   │   └── main.tsx
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/SkillifyX.git
cd SkillifyX
```

### 2. Install frontend dependencies

```bash
cd client
npm install
```

### 3. Install backend dependencies

Open another terminal:

```bash
cd server
npm install
```

### 4. Configure environment variables

Create a `.env` file inside the `server` directory.

Add the required configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
EMAIL=your_email
APP_PASSWORD=your_email_app_password
```

Replace the placeholder values with your own credentials.

### 5. Run the backend

```bash
cd server
npm run dev
```

### 6. Run the frontend

In another terminal:

```bash
cd client
npm run dev
```

Open the local URL displayed by Vite in your browser.

## Project Objective

The objective of SkillifyX is to provide a centralized platform combining career insights, skill-gap exploration and startup-related information through an interactive web interface.

## Contributors

Developed as a collaborative project.

---

**Note:** Configure the required environment variables before running the application. Never commit credentials or `.env` files to GitHub.
