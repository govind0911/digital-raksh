# Digital Raksh

A beginner-friendly cybersecurity awareness website for older adults and families in India.

## Features
- Responsive React + Vite website with 10 navigation destinations.
- Simple learning guides, banking/UPI advice, WhatsApp and password safety.
- Scam Detective with a real Claude API backend when configured, plus explicitly labelled prepared demo examples.
- Local URL structure checker. It never visits or opens the submitted URL.
- Fictional UPI safety simulation.
- Ten-question scenario quiz with local progress.
- Emergency guide with 1930 and the official cybercrime portal.
- Light/dark theme, larger text, high contrast and browser text-to-speech for lessons.

## Requirements
Install Node.js 20 or newer and npm.

## Install
From this project folder:
```bash
npm install
cd backend && npm install && cd ..
cp .env.example backend/.env
```
On Windows, copy `.env.example` to `backend/.env` using File Explorer if `cp` is unavailable.

## Configure live AI (optional)
1. Create an Anthropic API account and generate an API key.
2. Open `backend/.env`.
3. Set `ANTHROPIC_API_KEY=your_real_key`.
4. Keep this key private. Never put it in `src/`, a `VITE_` variable, or GitHub.
5. The backend uses `claude-3-5-haiku-latest`. Availability, pricing and quotas depend on the provider and account; verify them in Anthropic's current console. API usage may be billable. Live AI is not required for the prepared demo examples.

Without a key, the server health endpoint reports `demo-only`; live analysis returns a clear configuration error. Demo examples work without a key.

## Run locally
Open a terminal in the project folder:
```bash
npm run dev
```
Frontend: http://localhost:5173  
Backend: http://localhost:3001/api/health

`npm run dev` starts Vite and the Express API together. To stop, press Ctrl+C.

## Test
- Open `/` and use the navigation.
- Open Scam Detective and select any DEMO MODE sample. It must show a DEMO EXAMPLE label.
- Configure the key and submit a harmless fictional sample to test live analysis.
- Open Link Checker and try `http://192.0.2.1/login`.
- Complete the quiz and refresh; progress should remain on this browser.
- Open Emergency Help and test the 1930 telephone link and official portal link.
- Test theme, larger text, high contrast and lesson read-aloud controls.

## Production build
```bash
npm run build
```
The static frontend output is in `dist/`. The Express API must be deployed separately or served behind the same domain with a reverse proxy. Set `CLIENT_ORIGIN` to the deployed frontend origin and set `ANTHROPIC_API_KEY` in the backend host's secret/environment settings.

## Suggested free/low-cost deployment
- Frontend: Vercel, Netlify or Cloudflare Pages (build command `npm run build`, output `dist`).
- Backend: Render or another Node.js host (start command `npm start` from `backend`, or `node server.js` with backend as root).
- Free hosting plans and provider quotas change. Confirm current limits before relying on them for a live demo.

## Project structure
- `src/App.jsx`: page layouts, navigation and interactions.
- `src/data.js`: learning content, quiz questions and prepared demo results.
- `src/style.css`: responsive design system, themes and accessibility styles.
- `backend/server.js`: Express API and server-side Claude integration.
- `.env.example`: environment variable template. Copy it to `backend/.env`.

## Safety limitations
- This is educational software, not a bank, antivirus, URL reputation service or official government service.
- URL checks are heuristic and cannot determine whether a site is safe.
- AI analysis can be wrong. Never paste real OTPs, PINs, passwords, CVV or other private information.
- Submitted text is not persisted by this application; server logs contain only error messages, not submitted message content.
- No payment gateway or real transaction is connected.
- No money recovery is promised. Contact your bank and official cybercrime channels promptly.
