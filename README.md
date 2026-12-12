# AI-Powered Personalized Learning Recommendation System

A production-grade, responsive web application (with PWA support) built as a
college major project by **Vanshika Sahu**.

- Portfolio: https://sahuvanshika308-web.github.io/
- LinkedIn: https://www.linkedin.com/in/vanshika-sahu-ai/

The system diagnoses a learner with an 8-question adaptive quiz mapped to a
**prerequisite topic graph**, then generates a personalised, prerequisite-first
learning path and a time-boxed daily micro-plan. Every topic quiz updates
mastery in the database, logs weak sub-concepts, and automatically re-ranks
the path (**closed-loop adaptation**).

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router, TypeScript), Tailwind CSS, Lucide Icons, Recharts, dark/light mode, PWA manifest + service worker |
| Backend | Python FastAPI, Pydantic validation, SQLAlchemy ORM, SQLite (PostgreSQL via `DATABASE_URL`) |
| AI Engine | Configurable LLM client (Gemini / OpenAI via `.env` API key) **with a deterministic rule-based + prerequisite-graph fallback** — works 100% locally with no API key |

## Architecture

```
Browser (Next.js PWA, :3000)
        │  REST / JSON  (NEXT_PUBLIC_API_URL)
        ▼
FastAPI backend (:8000, OpenAPI at /docs)
        ├── Recommendation engine (app/engine.py)  ── rule-based, always available
        ├── LLM client (app/llm.py)                ── optional, Gemini/OpenAI
        └── SQLAlchemy ORM ──► SQLite (default) / PostgreSQL (DATABASE_URL)
```

## Folder Structure

```
ai-learning-recommendation-system/
├── README.md
├── backend/
│   ├── requirements.txt
│   ├── .env.example
│   ├── app/
│   │   ├── main.py        # FastAPI app + all API routes
│   │   ├── database.py    # engine/session (SQLite ↔ PostgreSQL)
│   │   ├── models.py      # SQLAlchemy models
│   │   ├── schemas.py     # Pydantic request schemas
│   │   ├── seed.py        # 2 tracks, 18 topics, 36 resources, quizzes
│   │   ├── engine.py      # deterministic recommendation engine
│   │   └── llm.py         # optional Gemini/OpenAI client + fallback
│   └── tests/
│       └── test_engine.py # unit tests for the pure engine
└── frontend/
    ├── package.json
    ├── .env.example
    ├── app/
    │   ├── page.tsx               # landing
    │   ├── onboarding/page.tsx    # profile + 8-question diagnostic
    │   ├── dashboard/page.tsx     # diagnosis, micro-plan, roadmap, analytics
    │   ├── learn/[topicId]/page.tsx  # resources, practice, timed mastery quiz
    │   ├── catalog/page.tsx       # resource library + prerequisite graph
    │   ├── layout.tsx / globals.css
    ├── components/Nav.tsx         # navigation + dark/light toggle
    ├── lib/api.ts                 # typed API client
    └── public/                    # PWA manifest, icon, service worker
```

## Database Schema (summary)

| Table | Purpose |
|---|---|
| `learner_profiles` | Goal, track, level, preferred format, daily minutes, streak |
| `topics` | 18 seeded topics across DSA and Full-Stack tracks |
| `topic_prerequisites` | Edges of the prerequisite graph (topic → prerequisite) |
| `resources` | 36 curated resources (real MDN / freeCodeCamp / LeetCode / GeeksforGeeks / official-doc URLs only) |
| `quiz_questions` | Diagnostic (8 per track) + topic mastery questions, with sub-concept tags |
| `mastery_records` | Per-topic mastery %, weak sub-concepts, spaced-repetition review date |
| `quiz_attempts` | Score, accuracy, time taken, weak sub-concepts per attempt |
| `micro_plan_tasks` | Today's Learn / Practice / Revise checklist with completion state |

## How to Run

### 1. Backend (terminal 1)

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate     macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # optional; defaults work with no API key
uvicorn app.main:app --reload --port 8000
```

- API: http://localhost:8000/health
- Interactive OpenAPI docs: http://localhost:8000/docs
- The database (`learning.db`) is created and seeded automatically on first start.

### 2. Frontend (terminal 2)

```bash
cd frontend
npm install
cp .env.example .env.local  # NEXT_PUBLIC_API_URL=http://localhost:8000
npm run dev
```

Open http://localhost:3000

### Tests

```bash
cd backend
python tests/test_engine.py     # pure recommendation-engine unit tests
```

## Environment Variables

Backend (`backend/.env`):

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | `sqlite:///./learning.db` | Set to `postgresql://user:pass@localhost:5432/learning` to switch DB |
| `CORS_ORIGINS` | `http://localhost:3000` | Allowed frontend origins |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | empty / `gemini-1.5-flash` | Optional LLM recommendations |
| `OPENAI_API_KEY` / `OPENAI_MODEL` | empty / `gpt-4o-mini` | Optional LLM recommendations |

Frontend (`frontend/.env.local`): `NEXT_PUBLIC_API_URL=http://localhost:8000`

> With no LLM key set, the deterministic rule-based engine answers every
> request — the app is fully demo-ready offline.

## API Overview

| Method & path | Purpose |
|---|---|
| `GET /health` | Status + whether an LLM key is configured |
| `POST /api/onboarding/profile` | Create learner profile |
| `GET /api/diagnostic/{track}` | 8-question diagnostic for the track |
| `POST /api/diagnostic/submit` | Grade diagnostic, seed mastery, return recommendations |
| `GET /api/dashboard/{learner_id}` | Diagnosis, today's micro-plan, roadmap, mastery chart, revision alerts |
| `PATCH /api/tasks/{task_id}` | Toggle a micro-plan task (updates streak) |
| `GET /api/topics?track=dsa` | Topics with prerequisite ids |
| `GET /api/topics/{id}?learner_id=` | Resources, practice tasks, quiz, mastery |
| `POST /api/topics/{id}/quiz/submit` | Grade quiz → update mastery → re-ranked path |
| `GET /api/catalog?search=&track=&difficulty=&resource_type=` | Searchable resource library + prerequisite graph |
| `GET /api/analytics/{learner_id}` | Attempts history, average mastery, streak |

## Recommendation Engine Rules

Both the LLM prompt and the rule-based fallback enforce the same rules and
return the same strict JSON shape:
`learner_diagnosis`, `priority_learning_path`, `today_micro_plan`,
`next_assessment_trigger`, `motivational_note`.

1. **Prerequisite-First** — a topic is blocked while any prerequisite mastery < 60%.
2. **Zone of Proximal Development** — topics with partial mastery rank highest.
3. **Modality Matching** — resources matching the preferred format (Video /
   Hands-on Coding / Reading) are cited first.
4. **Spaced Repetition** — weak topics get a review date (1/3/7 days by mastery)
   and surface as revision alerts when due.
5. **Strict Resource Grounding** — only `resource_ids` present in the seeded
   catalog are ever cited; URLs are never invented.
6. **Time-boxed plan** — today's Learn / Practice / Revise tasks sum exactly
   to the learner's daily study budget.

## Demo Flow (for viva / presentation)

1. Start backend + frontend (commands above), open http://localhost:3000.
2. **Onboarding:** choose goal *DSA & Placements*, format *Video*, 60 min/day.
3. Take the **8-question diagnostic** — deliberately miss the Arrays question.
4. **Dashboard:** show the diagnosis card (Arrays appears as a critical gap),
   today's 60-minute micro-plan, the roadmap (Graphs is *not* recommended yet —
   its prerequisite is below 60%), and the mastery chart.
5. Open **Arrays & Strings**, show curated resources + practice tasks, take the
   **timed mastery quiz** and score well.
6. Return to the dashboard: mastery updated, weak sub-concepts logged, path
   **re-ranked automatically** — the closed loop.
7. **Catalog:** search "react", filter by difficulty/format, and walk through
   the prerequisite graph.
8. Toggle **dark mode**, resize to mobile, and mention PWA installability.
9. Show `/docs` for the API and explain the LLM/fallback design: add a
   `GEMINI_API_KEY` to `backend/.env`, restart, and the same JSON contract is
   served by the LLM with identical grounding rules.

## Seed Data

- **2 complete tracks:** Data Structures & Algorithms and Full-Stack Web Development
- **18 interconnected topics** with a real prerequisite graph
- **36 curated resources** — stable, well-known pages only (MDN, freeCodeCamp,
  LeetCode, GeeksforGeeks, react.dev, nextjs.org, official docs)
- **8 diagnostic questions per track** + 3 mastery questions per topic (54 total),
  each tagged with a sub-concept for weak-area detection

No fake learner data is seeded — profiles, mastery and attempts are created
only through real use of the app.
