
A SaaS web application for generating SEO-friendly content using React, Tailwind CSS, Node.js, and SQLite.

## Features

- Authentication with email/password and Google OAuth
- Dashboard for content generation
- SEO-friendly content generation
- Results page with editor-style viewer
- Download options (TXT, DOCX)
- Responsive design

## Project Structure

```
content-generator/
├── frontend/         # React + Tailwind CSS frontend
├── backend/          # Node.js + Express + SQLite backend
├── package.json      # Root package.json for scripts
└── .env              # Environment variables
```

## Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)

## Setup Instructions

1. Clone the repository

```bash
git clone <repository-url>
cd content-generator
```

2. Create a `.env` file in the root directory based on `.env.example`

```bash
cp .env.example .env
```

3. Update the `.env` file with your credentials:
   - `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` for Google OAuth
   - `OPENAI_KEY` for content generation

4. Install dependencies

```bash
npm install
```

5. Start the development servers

```bash
npm run dev
```

This will start both the frontend (React) and backend (Node.js) servers.

Alternatively, you can run only the backend server:

```bash
npm run server
```

## Database

The application uses SQLite for data storage. The database will be automatically initialized when you start the backend server.

