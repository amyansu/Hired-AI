# 🚀 Hired AI

### Your AI-Powered Career Companion

Hired AI is an AI-powered job search platform that helps job seekers analyze and optimize their resumes, improve ATS compatibility, discover relevant job opportunities, and streamline their job application process.

---

## ✨ Features

### 🔐 Authentication
- **User Authentication** – Secure signup and login using JWT.

### 📄 Resume Management & AI Analysis
- **Resume Upload** – Upload and parse PDF resumes.
- **AI Resume Analyzer** – Analyze resumes and get actionable feedback.
- **ATS Score Checker** – Evaluate resume compatibility with job descriptions.
- **Resume Optimizer** – Get AI-powered resume improvement suggestions.
- **AI Resume Builder** – Create professional, ATS-friendly resumes.

### 🎯 Job Matching & Discovery
- **Smart Job Matching** – Find relevant jobs based on skills and experience.
- **Job Discovery** – Fetch job opportunities from external job APIs.
- **Skill Gap Analysis** – Identify missing skills and areas for improvement.
- **Job Tracker** – Track and manage job applications.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, TypeScript, Tailwind CSS, Shadcn UI |
| Backend | Node.js, Express.js, TypeScript |
| Database | PostgreSQL, Neon DB, Drizzle ORM |
| Vector Search | pgvector |
| AI & LLM | Google Gemini, LangChain, LangGraph |
| Validation | Zod |
| Authentication | JWT, bcryptjs |

---

## 📁 Project Structure

```text
Hired-AI/
├── client/       # React frontend
├── server/       # Express backend
└── README.md
```

---

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd Hired-AI
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file inside the server directory:

```env
PORT=5000
NODE_ENV=development
DATABASE_URL=
JWT_SECRET=
JWT_EXPIRES_IN=1d
GEMINI_API_KEY=
```

Start the backend:

```bash
npm run dev
```

### 3. Frontend Setup

```bash
cd client
npm install
npm run dev
```

---

## 🗺️ Development Status

🚧 **Currently Under Development**

---

⭐ If you find this project interesting, consider giving it a star!

