# UNHIRED
### From Potential to Placement.

UNHIRED is an individual career-readiness and skill-development project focused on helping learners explore career paths, practice practical skills, complete assessments, and prepare for placement opportunities.

## Platform Overview

The platform brings career exploration and hands-on practice into one experience.

## Main Features

- Career dashboard and learning progress
- Career-path exploration
- Interactive job-skill simulations
- Skill assessments and task workflows
- AI-assisted review workflows
- User authentication
- E-certificate page
- Responsive web interface

Feature availability depends on the configured backend services.

## Technology

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- Framer Motion
- Lucide React

### Backend
- Node.js
- Express
- MongoDB and Mongoose
- Firebase Admin
- Gemini integrations

## Repository Structure

```text
UNHIRED/
├── frontend/
│   ├── public/
│   └── src/
├── backend/
│   └── src/
└── Readme.md
```

## Local Setup

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend

```bash
cd backend
npm install
npm run dev
```

## Environment Configuration

Configure environment variables locally. Never commit secrets or service-account credentials.

Backend configuration may include:

- `PORT`
- `NODE_ENV`
- `MONGODB_URI`
- `JWT_SECRET_KEY`
- `FIREBASE_SERVICE_ACCOUNT`
- `GEMINI_API_KEY`
- `FRONTEND_URL`

Frontend configuration may include:

- `VITE_API_URL`
- Any Firebase client configuration variables required by the application

Use the variable names referenced by the source code and keep credentials in local environment files.

## Build and Quality Checks

From the frontend directory:

```bash
npm run lint
npm run build
```

## Project Identity

**UNHIRED — From Potential to Placement.**

An individual software project maintained by [Ravikumar Yadav](https://github.com/Raviyadav0726).