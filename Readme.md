# UNHIRED
### From Potential to Placement.

UNHIRED is a career-readiness and skill-development platform designed to help students practice real-world job skills, explore career paths, complete skill assessments, and track their learning progress.

---

## About the Project

UNHIRED brings career exploration, practical simulations, skill assessments, and AI-powered feedback together in one platform.

The goal is to help students understand their strengths, improve their skills, and become better prepared for placement opportunities.

## Features

- **Career Dashboard:** Track learning progress, milestones, and domain activity.
- **Career Simulations:** Explore practical career-oriented simulation tasks.
- **Skill Assessments:** Complete domain-based daily assessments.
- **AI-Powered Reviews:** Receive AI-generated feedback on submitted responses.
- **Progress Tracking:** Monitor completed assessment days and domain progress.
- **Authentication:** Email/password authentication and Google/GitHub sign-in.
- **E-Certificates:** Access the certificate section of the platform.

Some career paths and sections may still be under development.

## Technology Stack

### Frontend
- React 19
- TypeScript
- Vite
- Tailwind CSS v4
- shadcn/ui
- Lucide React
- React Router
- Framer Motion
- Recharts
- Firebase Authentication

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Tokens (JWT)
- bcryptjs
- Firebase Admin SDK
- Google Gemini AI

## Project Structure

```text
UNHIRED/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── server.js
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── lib/
│   │   └── pages/
│   ├── package.json
│   └── vite.config.ts
│
└── Readme.md
```

## Getting Started

### Prerequisites

Install the following before running the project:

- Node.js (LTS recommended)
- npm
- MongoDB connection
- Firebase project configuration
- Google Gemini API key (for AI review functionality)

### 1. Clone the repository

```bash
git clone https://github.com/Raviyadav0726/unHired.git
cd unHired
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET_KEY=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
FIREBASE_SERVICE_ACCOUNT=your_firebase_service_account_json
```

The Firebase service account can alternatively be supplied through a local `serviceAccountKey.json` file in the backend directory. Never commit this file.

Start the backend:

```bash
npm run dev
```

### 3. Set up the frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the `frontend` directory:

```env
VITE_API_URL=http://localhost:5000

VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
VITE_FIREBASE_MEASUREMENT_ID=your_firebase_measurement_id
```

Start the frontend:

```bash
npm run dev
```

The Vite development server will display the local URL in the terminal.

## Available Scripts

### Frontend

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Type-check and build production assets |
| `npm run lint` | Run Oxlint |
| `npm run preview` | Preview production build |

### Backend

| Command | Description |
|---|---|
| `npm run dev` | Start backend in development mode |
| `npm start` | Start backend using Nodemon |

## API Overview

The backend currently exposes these API routes:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/signup` | Register using email/password |
| POST | `/api/login` | Login using email/password |
| POST | `/api/logout` | End session |
| POST | `/api/firebase-auth` | Firebase authentication |
| GET | `/api/profile` | Retrieve user profile |
| GET | `/api/dash` | Retrieve dashboard data |
| GET | `/api/milestone` | Retrieve assessment milestones |
| POST | `/api/update-domain` | Update domain progress |
| POST | `/api/evaluate-assessment` | Submit an assessment |
| POST | `/api/full-ai-review` | Generate full AI review |

Protected endpoints require valid authentication.

## Security Notes

- Never commit `.env` files or service account credentials.
- Keep backend API keys and JWT secrets private.
- Configure Firebase authorized domains before enabling production OAuth.
- Configure backend CORS for the frontend deployment domain.
- Use environment variables for deployment configuration.

## Project Team

Developed by:

- **Akshita Yadav**
- **Ravikumar Yadav**
- **Harsh Sankhe**

## Repository

[UNHIRED on GitHub](https://github.com/Raviyadav0726/unHired)

---

*UNHIRED — From Potential to Placement.*