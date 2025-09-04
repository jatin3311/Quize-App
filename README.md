# Quiz App (React + Vite + Tailwind)

A clean, responsive Quiz App that loads questions from Open Trivia DB (or a local JSON fallback), tracks score, and shows detailed results.

## Features
- One question at a time with 4 options
- Score tracking and results summary
- Progress indicator and per-question 30s timer (auto-locks on timeout)
- Restart quiz
- Difficulty levels (Any/Easy/Medium/Hard) when using API
- Source toggle: API or local `questions.json`
- Persistent best score via `localStorage`
- Accessible keyboard/focus states, ARIA live regions
- Responsive TailwindCSS UI
- React Router: `/quiz` and `/results`

## Tech
- React 18 + Vite
- TailwindCSS
- React Router v6

## Getting Started

```bash
# 1) Install deps
npm install

# 2) Run dev server
npm run dev

# 3) Build
npm run build
npm run preview
```

Open http://localhost:5173 in your browser.

## Notes
- API: `https://opentdb.com/api.php?amount=10&type=multiple` (+ `difficulty` param when selected)
- If network fails or you prefer offline, switch Source to **Local** (uses `public/questions.json`).

## Architecture
- `src/pages/Quiz.jsx`: core quiz flow, fetching, selection, timer, navigation.
- `src/pages/Results.jsx`: summary of answers, restart, score display.
- `src/components/QuestionCard.jsx`: presentational component for question + options + progress.
- `src/hooks/useTimer.js`: simple timer hook.
- `src/utils.js`: decode HTML entities and shuffle helper.
- Styling with Tailwind; minimal custom classes.

## Accessibility
- Buttons are keyboard focusable with visible focus ring.
- `aria-live="polite"` for status/score updates and timers.
- Clear contrast and large tap targets.

## Deploy
You can deploy easily to Netlify, Vercel, or GitHub Pages. For example, with Netlify:
- Build command: `npm run build`
- Publish directory: `dist`

## Testing Considerations
- Handles network errors and provides a local fallback.
- Prevents progressing without selection (unless you use **Skip**, which is explicit).
- Works on desktop and mobile; progress bar for clarity.
