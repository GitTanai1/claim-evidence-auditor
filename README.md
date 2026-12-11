# Claim Evidence Auditor

**[Open the live application](https://claim-evidence-auditor.vercel.app)** · **[API health](https://claim-evidence-auditor-api.onrender.com/api/health)**

Claim Evidence Auditor is a human-directed research-review environment. It turns highlighted passages and notes into concrete experimental branches, records repeated trials and decisions, then returns a provenance-linked write-up tied back to the original claim.

## Review flow

```mermaid
flowchart LR
  R[Reading highlights and notes] --> C[Selected claims]
  C --> P[Proposed interventions]
  P --> X[Repeated experiments]
  X --> G[Grades and branch decisions]
  G --> W[Evidence-linked write-up]
```

1. Import a Papiers library or begin in the in-app demo mode.
2. Choose the claims worth testing.
3. Review proposals designed to alter one experimental knob at a time.
4. Dispatch, replay, and grade experimental branches.
5. Compare results, ask follow-up questions, and produce a source-linked summary.

## Architecture

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Web client | Vite, React, TypeScript | Claim selection, experiment review, replay, and demo mode. |
| API | FastAPI, Uvicorn | Session, planning, grading, replay, and write-back endpoints. |
| Workflow | Python, LangGraph, Anthropic/OpenAI | Structured claim and experiment workflow. |
| Optional execution | Modal | Remote experiment runner when configured. |
| Integrations | Papiers CLI/API | Library, highlights, and notes import/write-back. |
| Hosting | Vercel + Render | Frontend and public FastAPI API. |

The internal Python module stays named `litmus` for import compatibility; the distributable CLI is `claim-evidence-auditor`.

## Run locally

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
python -m pip install .
uvicorn litmus.api:app --reload --port 8000
```

Then, in a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

Set `VITE_API_URL=http://localhost:8000` in `frontend/.env.local`, or set `VITE_DEMO_ONLY=1` for a browser-only demonstration.

## Configuration and data handling

| Variable | Purpose |
| --- | --- |
| `ANTHROPIC_API_KEY` | Default Claude-backed live workflow. |
| `OPENAI_API_KEY` | Required with `LLM_PROVIDER=openai`. |
| `LLM_PROVIDER` / `LLM_MODEL` | Select the structured-output provider/model. |
| `PAPIERS_TOKEN` | Optional Papiers library access. |
| `FRONTEND_ORIGIN` | Allowed Vercel origin for the Render API. |
| `VITE_API_URL` | Public Render API URL injected at Vercel build time. |

No AI-provider, Papiers, or Modal credential is stored in Git. The deployed frontend’s demo path is available without those credentials. A fully live claim-to-experiment workflow requires the operator to configure the relevant provider and integration secrets in Render.

## Deployment

- **Frontend:** [Vercel](https://claim-evidence-auditor.vercel.app), built from `frontend/`.
- **Backend:** [Render](https://claim-evidence-auditor-api.onrender.com/api/health), built from `backend/` with the repository’s pinned Python version.
- **Runtime configuration:** Vercel points `VITE_API_URL` at Render; Render restricts browser access with `FRONTEND_ORIGIN`.

## Limitations

Claim Evidence Auditor structures research review—it does not validate a scientific conclusion on its own. Result quality depends on the source material, experimental controls, provider responses, and human review. Modal-backed execution and Papiers write-back are optional integrations, not guarantees of the public demo.

## Attribution

Keep [CITATION.cff](CITATION.cff) with derived research work, and retain the existing third-party attribution files under `backend/litmus/experiments/` when redistributing their associated material.
