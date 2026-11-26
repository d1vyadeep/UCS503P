# LEXIA

LEXIA is an AI-powered accessibility reading platform that provides adaptive reading settings, Gemini-based simplification and summaries, browser read aloud, a personal library, assessments, practice exercises, and progress tracking.

## Access the project

- Website: [https://ucs-503-p.vercel.app/](https://ucs-503-p.vercel.app/)
- AI service health check: [https://lexia-qmrw.onrender.com/](https://lexia-qmrw.onrender.com/)

The free Render service can sleep after inactivity; retry the first AI request if it takes longer than expected.

## Technology

- React and Vite frontend
- Django AI orchestration service
- Google Gemini API for simplification and summaries
- Supabase Auth and PostgreSQL with Row Level Security
- Web Speech API for local browser read aloud
- Vercel frontend deployment and Render backend deployment

## Local setup

### Frontend

```powershell
cd frontend
Copy-Item .env.example .env
npm install
npm run dev
```

`frontend/.env` requires:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_publishable_key
VITE_AI_SERVICE_URL=http://localhost:8000
```

### Django service

```powershell
cd ai-service
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python manage.py runserver
```

Apply every SQL file in `supabase/migrations/` in the Supabase SQL Editor before creating test accounts.

## Deployment safety

Only the Supabase publishable key belongs in the frontend. Keep `GEMINI_API_KEY`, `DJANGO_SECRET_KEY`, and Supabase secret or service keys only in the Render environment; never commit them and never place them in Vercel.

## Team

- Nandini Sharma - 1024170445
- Divyadeep Singh - 1024170435

UCS503 Software Engineering Project, Thapar Institute of Engineering and Technology.
