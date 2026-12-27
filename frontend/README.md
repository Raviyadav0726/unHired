# UNHIRED — Frontend

The frontend application for **UNHIRED**, a career-readiness and skill-development platform.

Built with React, TypeScript, Vite, and Tailwind CSS.

## Features

- Responsive career dashboard
- Career simulation interface
- Domain-based skill assessments
- AI review interface
- Learning progress visualization
- Authentication with email/password and Firebase OAuth
- Certificate section

## Tech Stack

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

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm
- Running UNHIRED backend
- Firebase project configuration

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env` file in the frontend directory:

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

Use the Firebase configuration belonging to your own Firebase project.

### Run Development Server

```bash
npm run dev
```

### Production Build

```bash
npm run build
```

### Run Linter

```bash
npm run lint
```

### Preview Production Build

```bash
npm run preview
```

## Backend Connection

The frontend communicates with the UNHIRED Express backend.

Set `VITE_API_URL` to the backend base URL. The backend must allow the frontend origin through its CORS configuration.

## Project Structure

```text
frontend/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── auth/
│   │   ├── layout/
│   │   ├── routes/
│   │   └── ui/
│   ├── context/
│   ├── hooks/
│   ├── lib/
│   ├── pages/
│   ├── App.tsx
│   ├── App.css
│   └── index.css
├── index.html
├── package.json
└── vite.config.ts
```

## Team

- Akshita Yadav
- Ravikumar Yadav
- Harsh Sankhe

## Repository

[UNHIRED — GitHub](https://github.com/Raviyadav0726/unHired)