# Samvaad

<div align="center">

**AI debate practice platform: run full parliamentary debates against AI speakers and get adjudicated like a real tournament.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-samvaad-blue?style=for-the-badge)](https://samvaad-frontend-delta.vercel.app/)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?logo=google&logoColor=white)

[Features](#features) • [How it works](#how-it-works) • [Quick start](#quick-start) • [API](#api-reference) • [Project structure](#project-structure)

</div>

---

## Why Samvaad

Competitive debaters need two things that are hard to find: people to debate against and experienced adjudicators to judge them. Samvaad fills both seats with AI. You pick a format and a motion, speak your case out loud, and AI speakers argue the other benches. When the round ends, an AI adjudicator scores every speaker on Matter, Manner and Method, maps the key clashes and explains the result.

## Features

### Full debate rounds
- **Asian Parliamentary, British Parliamentary and World Schools** formats, each with its own speaker order and timings
- **1v1 debate** against an AI opponent for quick practice
- **AI speeches and Points of Information** generated in context of what has already been said
- **Speech to text** with the Web Speech API, so you speak instead of type
- **Text to speech** for AI speeches, with a speech timer and audio cues
- **PDF export** of the full debate transcript

### AI adjudication
- Scores each speaker on **Matter, Manner and Method**
- **Clash analysis**: identifies the main points of contention and who won each one
- **Team rankings** with a written justification
- **Custom adjudication**: upload any debate transcript (PDF or TXT) and get a full adjudication

### Practice tools
- **Rebuttal trainer**: the AI makes an argument, you rebut it, and you get coaching feedback
- **Motion library** with filters and a random motion picker
- **XP and levels**: 20 levels from *Novice Debater* to *Legendary Orator*, plus a global leaderboard

## How it works

```mermaid
flowchart LR
    U[Debater] -->|speech| FE[React frontend<br/>Web Speech API]
    FE -->|REST + JWT| BE[Express API]
    BE --> DB[(MongoDB)]
    BE -->|speeches, POIs| G[Google Gemini]
    BE -->|adjudication| G
    BE -->|PDF/TXT transcripts| P[pdf-parse]
```

1. The frontend runs the round: speaker order, timers, live transcription and text to speech.
2. For AI speakers, the backend sends the motion, the speaker's role and the debate so far to Gemini and returns a speech or a POI.
3. At the end of the round, the full transcript goes to the adjudication endpoint, which asks Gemini for structured scores, clashes and rankings and stores the result in MongoDB.

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, Vite, Tailwind CSS, React Router, Lucide icons, jsPDF |
| Backend | Node.js, Express (ES modules) |
| Database | MongoDB with Mongoose |
| AI | Google Gemini (`@google/generative-ai`) |
| Auth | JWT access and refresh tokens in HTTP-only cookies, bcrypt |
| Uploads | Multer, pdf-parse |

## Quick start

### Prerequisites
- Node.js 18 or newer
- A MongoDB database (local or Atlas)
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)

### 1. Backend

```bash
git clone https://github.com/priyanshuraj27/Samvaad.git
cd Samvaad/backend
cp .env.example .env    # fill in MONGODB_URI, the JWT secrets and GEMINI_API_KEY
npm install
npm run dev             # http://localhost:3000
```

### 2. Frontend

```bash
cd ../Frontend
echo "VITE_API_BASE_URL=http://localhost:3000" > .env
npm install
npm run dev             # http://localhost:5173
```

Open http://localhost:5173, create an account and start a debate from the dashboard.

### Environment variables

| Variable | Where | Purpose |
|----------|-------|---------|
| `PORT` | backend | API port (default `3000`) |
| `CORS_ORIGIN` | backend | Frontend URL allowed by CORS |
| `MONGODB_URI` | backend | MongoDB connection string |
| `ACCESS_TOKEN_SECRET`, `ACCESS_TOKEN_EXPIRY` | backend | Access token signing |
| `REFRESH_TOKEN_SECRET`, `REFRESH_TOKEN_EXPIRY` | backend | Refresh token signing |
| `GEMINI_API_KEY` | backend | Speech generation and adjudication |
| `VITE_API_BASE_URL` | frontend | Backend URL (default `http://localhost:3000`) |

## API reference

All routes are under `/api/v1`. Routes marked 🔒 need a logged-in user.

| Method | Route | Description |
|--------|-------|-------------|
| `POST` | `/users/register` | Create an account |
| `POST` | `/users/login` | Log in, sets auth cookies |
| `POST` | `/users/refresh-token` | Get a new access token |
| `POST` | `/users/logout` 🔒 | Log out |
| `GET` | `/users/current-user` 🔒 | Current user profile |
| `PATCH` | `/users/update-account` 🔒 | Update profile details |
| `POST` | `/users/change-password` 🔒 | Change password |
| `POST` | `/debates` 🔒 | Create a debate session |
| `GET` | `/debates` 🔒 | List your sessions |
| `GET`, `PUT`, `DELETE` | `/debates/:id` 🔒 | Read, update or delete a session |
| `POST` | `/debates/generate-speech` 🔒 | Generate an AI speech for a role |
| `POST` | `/debates/generate-poi` 🔒 | Generate a Point of Information |
| `POST` | `/adjudications` 🔒 | Adjudicate a debate transcript |
| `POST` | `/adjudications/upload` 🔒 | Adjudicate an uploaded PDF or TXT (`transcript` field) |
| `GET` | `/adjudications` 🔒 | List your adjudications |
| `GET`, `PUT`, `DELETE` | `/adjudications/:id` 🔒 | Read, update or delete an adjudication |
| `GET` | `/gamification` 🔒 | Your XP and level |
| `POST` | `/gamification/add-xp` 🔒 | Add XP |
| `GET` | `/gamification/levels` | All levels and XP thresholds |
| `GET` | `/gamification/leaderboard` | Top debaters |

## Project structure

```
Samvaad/
├── Frontend/                 # React + Vite app
│   └── src/
│       ├── screen/           # Pages: debate formats, adjudicator, trainer, motions, profile
│       ├── utils/            # Axios instance
│       └── App.jsx           # Routes
└── backend/                  # Express API
    └── src/
        ├── controllers/      # Users, debates, adjudication, gamification
        ├── models/           # Mongoose schemas
        ├── routes/           # /api/v1 routers
        ├── middlewares/      # JWT auth, file uploads
        └── utils/            # ApiError, ApiResponse, asyncHandler
```

## Roadmap

- Connect the analytics page to real session history
- Multilingual debates in Indian languages (Sarvam and Bhashini keys are already in `.env.example`)
- Live multiplayer rooms so human debaters can share a round

## Contributing

Issues and pull requests are welcome. For a larger change, please open an issue first so we can agree on the approach.

1. Fork the repo and create a branch: `git checkout -b feature/your-feature`
2. Make sure `npm run build` passes in `Frontend/`
3. Open a pull request describing what changed and why

## Authors

- **Priyanshu Raj**: [GitHub](https://github.com/priyanshuraj27) · [LinkedIn](https://www.linkedin.com/in/priyanshu-raj-iiitn/)
- **Bhuvan Goel**: [GitHub](https://github.com/bhuvangoel04) · [LinkedIn](https://www.linkedin.com/in/bhuvan-goel-8611b7287/)

## License

[MIT](LICENSE)
