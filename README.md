# AlgebraBuddy – AI Tutor for Class 8 Algebra

A personalised AI tutor built for the IIT Patna AI/ML Capstone (Project 1: AI Tutor).
Learners pick a topic and difficulty, then **Learn**, **Practice** and take **Quizzes** with hints, answer checking and a live progress panel.

**Live demo:** _add your Vercel URL here_

## Features
- Onboarding: name, level, topic (variables, expressions, linear equations, word problems) and difficulty
- Learn, Practice and Quiz modes
- Answer evaluation: hint first, full solution only after a second attempt
- Live progress: accuracy, strong areas and areas needing practice (session-based)
- Polite handling of off-topic questions and requests for direct answers
- Light and dark theme, responsive layout

## Tech stack
Plain HTML, CSS and JavaScript (ES modules) · Vercel serverless function · Google Gemini API

## Project structure
```
algebrabuddy/
├── api/
│   └── chat.js            # Serverless endpoint: validates input, calls Gemini
├── lib/
│   ├── systemPrompt.js    # Tutor personality and rules
│   └── validate.js        # Request validation
├── public/
│   ├── index.html
│   ├── css/styles.css
│   └── js/
│       ├── app.js         # UI, modes, progress tracking
│       └── api.js         # Client for /api/chat
├── tests/
│   └── validate.test.js   # Unit tests (npm test)
├── docs/
│   ├── architecture.md
│   ├── prompts-used.md
│   └── testing-report.md
├── .env.example
├── package.json
└── vercel.json
```

## Run locally
1. Get a free API key from [Google AI Studio](https://aistudio.google.com/).
2. `cp .env.example .env` and paste your key into `GEMINI_API_KEY`.
3. `npm i -g vercel`, then `npm run dev` and open the printed URL.

## Deploy
1. Push this repo to GitHub.
2. Import it at [vercel.com/new](https://vercel.com/new).
3. In Project Settings → Environment Variables, add `GEMINI_API_KEY`. Deploy.

## Tests
`npm test` (runs `node --test`) runs the validation unit tests (Node 18+, no dependencies).
