# Insight-AI
# Insight AI

**AI-Powered Developer Profile and Job Compatibility Analysis System**

Insight AI analyzes a developer's **GitHub repositories**, **resume**, and a target **job description** together, then compares them to show how well the profile fits the role. Instead of judging a resume in isolation, it checks resume claims against GitHub evidence and produces AI-based summaries, gap analysis, recommendations, and downloadable reports.

> Course project. Runs locally, with a built-in **demo mode** that works with sample data.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Pages](#pages)
- [Demo Mode](#demo-mode)
- [Screenshots](#screenshots)
- [Limitations](#limitations)
- [Author](#author)

---

## Features

**Authentication and users**
- GitHub OAuth login with "remember me"
- Profile page with account deletion
- Admin role: manage users and view all analyses

**Resume Analyzer**
- PDF upload with multiple stored versions
- Resume score, ATS score, and per-section ratings
- Skills grouped by category, shown in expandable result cards
- Copy or export results as PDF

**GitHub Repository Analyzer**
- Analyze by username or repository URL (private repos available after login)
- Explains what each project solves, the technologies used, and how it is implemented
- Repository-quality feedback and an overall profile summary
- Step-by-step progress display, results cached in the database
- Limited to 15 analyses per day

**Job Description Analyzer**
- Paste a job description, save and name multiple JDs
- Skills tagged as must-have or nice-to-have
- Learning roadmap based on the requirements

**Resume vs GitHub Comparison**
- Matched / missing skills table with green, amber, and red highlighting
- Skills that GitHub cannot confirm are labeled "can't be verified on GitHub"
- Projects are matched by similarity of description, not by name

**Job Match**
- Combines resume, GitHub, and job description
- Radar chart overview, then detailed matched and unmatched items
- Adjustable scoring weights
- Skill-gap learning plan, job-tailored resume suggestions, and ranking across multiple jobs

**Dashboard and Reports**
- Stat cards, skill coverage chart, recent activity, and a getting-started checklist
- Formal academic-style PDF reports (choose sections, save history, re-download or delete)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Tailwind CSS, Recharts |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| AI | Google Gemini API (called from the backend only) |
| External API | GitHub REST API, GitHub OAuth |
| Reports | PDFKit |

---

## Architecture

```
User
  |
React Frontend (Tailwind, Recharts)
  |  REST API
Node.js + Express Backend
  |-- GitHub API / OAuth
  |-- Gemini API
  |-- MongoDB Atlas
  |
Analysis Results --> Dashboard / PDF Reports
```

The Gemini API key and GitHub client secret stay on the server and are never exposed to the browser.

---

## Project Structure

```
Insight-AI/
├── insight-ai-frontend/    # React + Tailwind client
└── insight-ai-backend/     # Express + MongoDB + Gemini + GitHub OAuth + PDFKit
```

---

## Getting Started

### Prerequisites

- Node.js 18 or newer
- A MongoDB Atlas cluster (or a local MongoDB instance)
- A Google Gemini API key
- A GitHub OAuth App (callback URL pointing to your local backend)

### 1. Clone the repository

```bash
git clone https://github.com/rushithagurramkonda-cloud/Insight-AI.git
cd Insight-AI
```

### 2. Set up the backend

```bash
cd insight-ai-backend
npm install
cp .env.example .env     # then fill in your values
npm run dev
```

### 3. Set up the frontend

```bash
cd ../insight-ai-frontend
npm install
npm run dev
```

The frontend runs on the Vite/CRA dev port and talks to the backend over REST. Open the URL printed in the terminal.

---

## Environment Variables

Create a `.env` file in `insight-ai-backend/`. Names below are typical; use the exact names your code reads.

| Variable | Purpose |
|---|---|
| `PORT` | Backend port |
| `MONGODB_URI` | MongoDB Atlas connection string |
| `JWT_SECRET` | Secret used to sign session tokens |
| `GEMINI_API_KEY` | Google Gemini API key |
| `GITHUB_CLIENT_ID` | GitHub OAuth App client ID |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth App client secret |
| `CLIENT_URL` | Frontend URL (for CORS and OAuth redirects) |

> Never commit `.env`. Make sure it is listed in `.gitignore`.

---

## Pages

| Route | Purpose |
|---|---|
| `/login`, `/register` | Authentication |
| `/dashboard` | Overview, stats, activity, checklist |
| `/profile` | Account details, delete account |
| `/resume-analysis` | Upload and analyze resumes |
| `/github-analysis` | Analyze repositories and profile |
| `/job-description` | Save and analyze job descriptions |
| `/comparison` | Resume vs GitHub comparison |
| `/job-match` | Job compatibility and ranking |
| `/reports` | Generate and manage PDF reports |

All pages share a common collapsible sidebar and a top navbar with search and notifications.

---

## Demo Mode

The app includes a demo mode with sample data so every screen can be explored without live API keys or a connected account. Use it for presentations and localhost demos.

---

## Screenshots

Add screenshots to a `docs/screenshots/` folder and link them here:


---

## Limitations

- GitHub data only reflects public activity (plus private repos the user authorizes). Private or closed-source work is not captured.
- Match scores and AI suggestions are heuristic estimates to help self-assessment, not a validated hiring signal. Review all AI-generated suggestions before using them on a real resume.
- Resume analysis supports PDF files only.
- Intended for local use; not hardened for production deployment.

---

## Author

**Rushitha** — B.Tech Computer Science Engineering, VIT Chennai

