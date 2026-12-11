# Claim Evidence Auditor

> Turn the claims in your reading into experiments you can inspect.

Claim Evidence Auditor is a human-directed research review environment. It starts from highlighted passages and notes, turns selected claims into precise experimental branches, runs those branches with repeated trials, and returns a traceable write-up tied back to the original evidence.

## How a review works

1. Import a library of papers, highlights, and notes from Papiers—or start in demo mode.
2. Select the claims worth testing.
3. Review agent proposals that alter one experimental knob at a time.
4. Dispatch experiments; ClaimLab records progress, repeated runs, grades, and branch decisions.
5. Compare results, ask follow-up questions, and produce a provenance-linked summary.

```text
reading highlights → claims → proposed interventions → repeated experiments
                  → grades and decisions → evidence-linked write-up
```

## Architecture

- `frontend/` — Vite + React interface, including a self-contained demo experience.
- `backend/litmus/` — FastAPI API, session engine, experiment planner, grading, replay, and write-back logic.
- `backend/litmus/experiments/` — controlled experiment configuration and runners.
- `backend/litmus/modal_app.py` — optional Modal-backed remote experiment execution.

The internal Python module remains named `litmus` to preserve imports; the installed CLI is `claim-evidence-auditor`.

## Run locally

Start the backend:

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
python -m pip install .
uvicorn litmus.api:app --reload --port 8000
```

Then start the frontend:

```bash
cd frontend
npm ci
npm run dev
```

The client defaults to `http://localhost:8000`. Override it in `frontend/.env.local`:

```dotenv
VITE_API_URL=http://localhost:8000
```

Set `VITE_DEMO_ONLY=1` to ship the browser demo without depending on the live API.

## Configuration

| Variable | Purpose |
| --- | --- |
| `ANTHROPIC_API_KEY` | Required when using the default Claude provider. |
| `OPENAI_API_KEY` | Required when `LLM_PROVIDER=openai`. |
| `LLM_PROVIDER` / `LLM_MODEL` | Select and override the structured-output model. |
| `PAPIERS_TOKEN` | Enables server-side access to a Papiers library. |
| `FRONTEND_ORIGIN` | Allowed Vercel origin for the Render API. |
| `VITE_API_URL` | Render API URL exposed to the Vercel client at build time. |

## Deploy

- Deploy `frontend/` to Vercel using `frontend/vercel.json`.
- Deploy `backend/` to Render via the root `render.yaml`.
- In Vercel, set `VITE_API_URL` to the Render API URL.
- In Render, set `FRONTEND_ORIGIN` to the Vercel URL and add the provider credentials you use.

`GET /api/health` is the Render health endpoint. The live workflow may also require Modal credentials and the Papiers CLI, depending on which integrations are enabled.

## Operational note

Claim Evidence Auditor helps structure and audit research work; it does not make a result trustworthy by itself. Experimental assumptions, controls, and source evidence still require human review.
