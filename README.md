# VizKidd

<p align="center">
  <img src="docs/img/cover.jpg" alt="VizKidd cover" width="560">
</p>

Turns complex text into interactive SVG visualizations. Paste text, upload a PDF or scrape a URL, and VizKidd extracts the key concepts, highlights them in place and generates a diagram for each. Live at https://vizkidd.netlify.app/

## Architecture

<p align="center">
  <img src="docs/img/architecture.png" alt="VizKidd architecture" width="820">
</p>

The React frontend calls an Express API. The API checks the user's JWT with Supabase, calls Gemini and Claude for the AI work, and uses Stripe for payments.

## Features

- Flowcharts, concept maps, neural networks, technical diagrams and mindmaps as clean SVGs
- Text, PDF and URL input
- Concept extraction with positions in the text
- Voice assistant for questions about your content
- JWT auth, rate limiting, Helmet and strict CORS
- Credits via Stripe: 1 credit per visualization, 0.5 per regeneration

## Run locally

Needs Node.js 18+, a Supabase project, and Gemini and Anthropic API keys (Stripe is optional).

```bash
# frontend (http://localhost:5173)
cd frontend
npm install
cp env.template .env   # fill in your values
npm run dev

# backend (http://localhost:5000)
cd backend
npm install
cp env.template .env   # fill in your values
npm run dev
```

## Layout

- `frontend/`: React + TypeScript + Vite app
- `backend/`: Express + TypeScript API (routes, middleware, AI and Stripe services)
- `supabase/`: edge functions
- `netlify.toml`, `render.yaml`: frontend and backend deployment config

## API

All `/api/ai/*` routes need an `Authorization: Bearer <jwt>` header: `generate-svg`, `extract-concepts`, `extract-concepts-with-ranges`, `format-text`, `extract-pdf-text`, `answer-question`. Payments live under `/api/payments`, and `/api/health` is open.
