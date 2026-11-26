# UCS503P
This repository contains the UCS503 Software Engineering Project work. The deployed project is **LEXIA**, an AI-powered accessibility reading platform.
## LEXIA
- Live website: [https://ucs-503-p.vercel.app/](https://ucs-503-p.vercel.app/)
- AI service: [https://lexia-qmrw.onrender.com/](https://lexia-qmrw.onrender.com/)
- Project source and setup guide: [LEXIA/README.md](LEXIA/README.md)
The full LEXIA application is located in [`LEXIA/`](LEXIA/). It contains the React frontend, Django AI service, Supabase migrations, and detailed deployment instructions.


## Run locally

1. Install Node.js **with npm** (the current machine has Node but no npm available).
2. In `frontend/`, copy `.env.example` to `.env`. Add only the Supabase URL, publishable key, and Django service URL.
3. Run `npm install` and `npm run dev` in `frontend/`.
4. Install Python 3.11+ and create a virtual environment in `ai-service/`.
5. Install `requirements.txt`, copy `.env.example` to `.env`, and supply the Gemini key, Supabase JWKS URL, and Django secret there. Load these environment values before running Django.
6. Apply `supabase/migrations/20260917_lexia_foundation.sql` through the Supabase CLI or SQL Editor before creating test users.
