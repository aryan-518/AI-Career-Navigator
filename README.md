# AI-Powered Interview Preparation Platform

A full-stack MERN application that turns a candidate's resume, self-description, and a target job description into a personalized, AI-generated interview preparation report — plus an ATS-optimized, job-tailored resume you can download as a PDF.

## Features

- **User authentication** — register/login with JWT stored in an HTTP-only cookie, bcrypt-hashed passwords, and a token-blacklist model so logged-out tokens can't be reused.
- **AI interview report generation** — upload a resume (PDF), add a self-description and a job description, and get back:
  - A **match score** (0–100) between the candidate's profile and the job.
  - **Technical questions** likely to be asked, each with the interviewer's intention and a suggested answer.
  - **Behavioral questions**, structured the same way.
  - **Skill gaps** with a severity rating (low / medium / high).
  - A **day-wise preparation plan** with a focus area and concrete tasks for each day.
- **Resume ingestion** — resumes are parsed server-side from the uploaded PDF using `pdf-parse`; uploads are capped at 3 MB via Multer.
- **AI resume tailoring** — generate a new, ATS-friendly resume tailored to the job description, rendered from AI-generated HTML into a downloadable PDF using Puppeteer.
- **Report history** — every generated report is saved and can be listed or fetched by ID for the logged-in user.

## Tech Stack

**Frontend**
- React 19 + Vite
- React Router
- Axios
- SCSS

**Backend**
- Node.js + Express 5
- MongoDB + Mongoose
- Google Gemini API (`@google/genai`) for report and resume generation
- Zod + `zod-to-json-schema` for schema-constrained structured AI output
- JWT (`jsonwebtoken`) + `bcryptjs` for authentication
- Multer for file uploads, `pdf-parse` for resume text extraction
- Puppeteer for HTML-to-PDF rendering

## Project Structure

```
interview-ai-yt/
├── Backend/
│   ├── server.js
│   └── src/
│       ├── app.js                     # Express app setup (CORS, JSON, cookies, routes)
│       ├── config/
│       │   └── database.js            # MongoDB connection
│       ├── controllers/
│       │   ├── auth.controller.js     # register, login, logout, get-me
│       │   └── interview.controller.js# report generation, fetch, resume PDF export
│       ├── middlewares/
│       │   ├── auth.middleware.js     # JWT verification + blacklist check
│       │   └── file.middleware.js     # Multer config (3MB limit, memory storage)
│       ├── models/
│       │   ├── user.model.js
│       │   ├── interviewReport.model.js
│       │   └── blacklist.model.js
│       ├── routes/
│       │   ├── auth.routes.js
│       │   └── interview.routes.js
│       └── services/
│           └── ai.service.js          # Gemini prompts, structured output, PDF rendering
└── Frontend/
    └── src/
        ├── features/
        │   ├── auth/                  # login/register pages, auth context, hooks
        │   └── interview/              # home + interview pages, interview context, hooks
        ├── App.jsx
        └── app.routes.jsx
```

## API Reference

### Auth — `/api/auth`

| Method | Route         | Access  | Description                          |
|--------|---------------|---------|--------------------------------------|
| POST   | `/register`   | Public  | Register a new user                  |
| POST   | `/login`      | Public  | Log in with email + password         |
| GET    | `/logout`     | Public  | Clear the auth cookie, blacklist token |
| GET    | `/get-me`     | Private | Get the logged-in user's details     |

### Interview — `/api/interview`

| Method | Route                          | Access  | Description                                                        |
|--------|--------------------------------|---------|----------------------------------------------------------------------|
| POST   | `/`                             | Private | Upload resume (PDF) + self-description + job description → generate report |
| GET    | `/`                             | Private | List all interview reports for the logged-in user                  |
| GET    | `/report/:interviewId`          | Private | Get a single interview report by ID                                |
| POST   | `/resume/pdf/:interviewReportId`| Private | Generate and download a tailored, ATS-friendly resume PDF          |

## Getting Started

### Prerequisites
- Node.js
- A MongoDB instance (local or Atlas)
- A Google Gemini API key

### Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file in `Backend/`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GOOGLE_GENAI_API_KEY=your_gemini_api_key
```

Run the server:

```bash
npm run dev
```

The API will start on `http://localhost:3000`.

### Frontend Setup

```bash
cd Frontend
npm install
npm run dev
```

The app will start on `http://localhost:5173` (the backend's CORS config is set to allow this origin with credentials).

## How It Works

1. The user registers/logs in; the server issues a JWT in an HTTP-only cookie.
2. The user uploads a resume PDF along with a self-description and a job description.
3. The backend extracts text from the PDF (`pdf-parse`) and sends it, along with the self-description and job description, to the Gemini API with a Zod-defined response schema.
4. Gemini returns structured JSON (match score, questions, skill gaps, prep plan), which is saved to MongoDB and returned to the client.
5. On request, the same inputs can be sent back to Gemini to generate a tailored resume as HTML, which Puppeteer renders into a downloadable PDF.

## License

ISC
