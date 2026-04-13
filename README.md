# Mini EMR and Patient Portal

MERN exercise implementing:

- `\"/\"` patient portal login and dashboard
- `\"/admin\"` mini-EMR with patient, appointment, and prescription management
- Seeded data loaded from `server/data/data.json`
- Runtime data persisted to a JSON file

## Stack

- React + Vite
- Express
- File-backed JSON store

## Run locally (from patient-management folder)

1. Install dependencies: `npm install`
2. Optional: create `server/.env`
3. Optional: set `DATA_FILE_PATH` if you do not want to use `server/data/runtime-data.json`
4. Seed data: `npm run seed`
5. Start both apps: `npm run dev`

Client runs on `http://localhost:5173`
Server runs on `http://localhost:5000`

## Vercel deploy

This repo is configured for Vercel as:

- static frontend from `client/dist`
- serverless API from `api/[...path].js`

### Vercel settings

- Framework Preset: `Other`
- Build Command: `npm run build`
- Output Directory: `client/dist`

### Routing

- frontend routes like `/`, `/portal`, and `/admin` are served by the Vite app
- API routes continue to use `/api/*`

### Runtime data on Vercel

On Vercel, the app defaults `DATA_FILE_PATH` to `/tmp/runtime-data.json` so write operations can work during a function instance.

Important: `/tmp` is not durable storage. Patient/admin changes can be lost after a cold start, new deployment, or instance recycle.

For a real deployment, move runtime data to a persistent store such as a database or Vercel KV/Postgres.

## Sample login

- `mark@some-email-provider.net` / `Password123!`
- `lisa@some-email-provider.net` / `Password123!`

