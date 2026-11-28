# Dax AI v4 — installable AI chat powered by Gemini

A mobile-friendly, installable chat app with accounts, guest mode and saved chats, powered by Google Gemini (free tier works for chat).

## Requirements

- Node.js 20 or newer
- A free Gemini API key from https://aistudio.google.com/

## Run locally

1. Unzip the project.
2. Copy `.env.example` to `.env` and add your `GEMINI_API_KEY` and a long random `SESSION_SECRET`.
3. Run `npm install`, then `npm start`.
4. Open `http://localhost:3000`.

## Features

- **Accounts and guests:** Log in, Sign up, or Continue as guest. Guests get `GUEST_DAILY_LIMIT` messages a day, accounts get `USER_DAILY_LIMIT`. Passwords are hashed.
- **Saved chats:** accounts save chats on the server (they follow you across devices); guests save them in that browser.
- **Installable:** works as an app on phones and computers (see below).
- **Response styles:** Balanced, Casual, Detailed, Concise.
- **Google Search grounding** for current facts (turn off with `GEMINI_GROUNDING=false` if your model doesn't support it).

## Install it as an app (PWA)

Browsers only allow installing from **HTTPS** (or `localhost`), so deploy it first.

- **Android / Chrome / Edge / desktop:** open the site, then tap **Install app** in the sidebar (or the browser's install icon).
- **iPhone / iPad:** open the site in Safari, tap Share, then **Add to Home Screen**.
- **APK for Android:** once the site is live on HTTPS, paste its link into https://www.pwabuilder.com/ and download the Android package.

## Free tier notes

- Google's free tier has its own daily and per-minute caps, and they can change. When they're hit, the app shows a friendly "try again in a few minutes" message. Keep the daily limits in `.env` modest.
- On the free tier, Google may use your prompts to improve its products, so don't put anything private into the app.

## Deploy

Deploy to a Node.js host that supports environment variables (Render, Railway, Fly.io). Set `GEMINI_API_KEY` and `SESSION_SECRET` in the host's dashboard.

### Voice chat (Talk button)

The 🎙 button next to Send opens a live voice conversation with Gemini (`gemini-3.8-live` by default). Allow microphone access when asked, and use headphones for the best result. When you press End, the spoken conversation is saved into the chat as text.

- Your API key stays on the server; the browser talks to `/api/live`, which relays to Google.
- One voice session counts as one message against the daily limit, and ends after `LIVE_MAX_SECONDS` (300 by default).
- Optional settings in `.env`: `GEMINI_LIVE_MODEL`, `GEMINI_LIVE_VOICE`, `LIVE_MAX_SECONDS`, `GEMINI_LIVE_SEARCH`.
- Needs HTTPS (or localhost) for the microphone, and a host that supports WebSockets (Render, Railway, Fly, etc.).

### Keep accounts and chats across restarts (recommended)

Free hosts often wipe local files on restart. Point the app at a free Postgres database instead:

1. Create a free database at https://neon.tech (or Supabase).
2. Copy its connection string (looks like `postgresql://user:pass@host/db?sslmode=require`).
3. On your host, add it as the environment variable `DATABASE_URL` and redeploy.

Tables (`users`, `chats`) are created automatically on first start. The startup log says `Storage: Postgres` when it's working, and `/api/health` reports `"storage": "postgres"`.

Without `DATABASE_URL` the app falls back to JSON files in `DATA_DIR` (`data/` by default), which only survive restarts if you use a persistent disk. Existing file data is not migrated automatically, so accounts made before switching need to sign up again. Daily limits are kept in memory and reset on restart.

AI output may be incorrect. Verify important facts and calculations.
