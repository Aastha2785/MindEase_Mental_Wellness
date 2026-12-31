# MindEase V3

MindEase is a student wellness platform for private journaling, exploratory mood reflection, task management, breathing and meditation activities, and supportive chat. V3 uses a React/TypeScript frontend and an Express/TypeScript API backed by PostgreSQL or Supabase.

> **Project status:** This repository contains the V3 application source. Some screens and workflows may still be under development or require a configured V3 database and provider credentials. Do not describe a feature as deployed or fully verified unless you have tested that exact workflow.

## Features in the V3 source

- Student signup and login with password hashing and JWT-based API authentication.
- Journal entry creation and history.
- Journal-based AI emotion analysis and daily/weekly summaries. These outputs are exploratory reflections, not validated psychological measurements or diagnoses.
- Task tracking.
- Meditation and breathing-session flows.
- AI chat and counselling-chat interfaces.
- Admin and counsellor-facing pages and API routes.

The project includes frontend pages and backend routes/controllers for these workflows. Their end-to-end behavior depends on the configured database, environment variables, and external AI provider. Some screens may still be placeholders; verify them before presenting them as complete.

## Technology

- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Backend:** Node.js, Express, TypeScript
- **Authentication:** bcryptjs and JSON Web Tokens
- **Database:** PostgreSQL / Supabase via `pg`
- **AI integration:** Groq SDK, called by the backend

## Run locally

### Requirements

- Node.js 20 or newer
- npm
- A PostgreSQL/Supabase database configured for the V3 schema
- A Groq API key if using AI-powered features

### 1. Configure environment variables

Create `backend/.env` from `backend/.env.example` and provide values for the V3 database URL, Groq API key, JWT secret, frontend origin, and server settings. Create `frontend/.env` from `frontend/.env.example` and set the backend API URL.

Use fresh credentials in your own environment. Never commit `.env` files or place real credentials in screenshots, notebooks, or archives.

### 2. Install dependencies

In one terminal:

```bash
cd backend
npm install
```

In another terminal:

```bash
cd frontend
npm install
```

### 3. Start the application

Start the API from the `backend` directory:

```bash
npm run dev
```

Start the web app from the `frontend` directory:

```bash
npm run dev
```

Vite prints the local frontend address, commonly `http://localhost:5173`. Configure `FRONTEND_URL` in the backend environment to match the frontend origin permitted by CORS.

## Database setup

Use a dedicated **MindEase V3** database. Review the SQL migrations in `database/migrations` against the current schema and apply only the migrations intended for that database, in order. Do not run these migrations against a V2 database or a database containing real user records without first confirming the schema and taking a backup.

## Privacy and responsible use

- Store only the information needed for the feature and protect database access with least-privilege credentials.
- Do not use real student journals or counselling conversations for demos or research without appropriate consent and safeguards.
- Treat AI-generated emotion labels and summaries as tentative reflections, not clinical assessments.
- Validate authentication, authorization, data deletion, and database-backed workflows before deployment.

## Repository hygiene

Install dependencies from the package manifests; do not commit `node_modules`, build output, local databases, or real `.env` files. Commit only `.env.example` files containing placeholder values.
