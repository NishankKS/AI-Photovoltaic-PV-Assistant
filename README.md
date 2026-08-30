# KI-PV-Assistent / AI Photovoltaic Assistant

*Empowerment statt Verunsicherung: empowerment instead of uncertainty.*

Built at **KI-Hackathon Energie '26** (Challenge 3, "Plankton PV") as a team project. This
repository is the part I worked on. An **independent, source-based** AI assistant that turns
current German PV/energy regulations, funding programs, and building/site data into a
traceable, cited initial assessment for decentralized energy projects (PV, storage, wallbox,
heat pump), instead of a potentially hallucinated chatbot answer.

---

## 🧩 The Problem

Anyone planning a PV system, a storage battery, a wallbox, or a heat pump faces contradictory
information: incomprehensible legal texts, outdated or speculative press coverage, hallucinating
chatbots, and advertising-driven platforms. The result (according to Plankton PV): **systems don't
get built at all – or are kept profit-optimized and too small.** Reliable information is hard to find.

---

## 🎬 Demo

**Video walkthrough** (silent, no audio, just the screen recording): a full end-to-end run
of the KI-PV-Assistent: entering project context, the technical initial assessment, the
roof-panel configurator, and the source-based assessment with the grounded PV-Chat.

<!--
  NOTE: Markdown renderers (GitHub, VS Code preview, most viewers) strip <iframe> and block
  JavaScript for security, so an inline YouTube *player* cannot render in a README. The standard
  reliable approach is a clickable thumbnail that links out to YouTube, used below.
-->
<div align="center">
  <a href="https://youtu.be/l-oEOvdLlZI" title="Watch the KI-PV-Assistent demo on YouTube">
    <img src="https://img.youtube.com/vi/l-oEOvdLlZI/maxresdefault.jpg" alt="▶ Watch the KI-PV-Assistent demo on YouTube" width="860">
  </a>
  <br>
  <em>▶ Click to watch the demo on YouTube</em>
</div>

No live demo link. This project isn't deployed anywhere. Run it locally (below) to try it.

### Screens

**1. Dashboard & initial assessment**: the intake form feeds a deterministic technical assessment
(solar score, kWp, annual yield) with an object-centric roof visualization.

<img src="docs/assets/Screenshot%20from%202026-06-18%2014-00-04.png" alt="Dashboard with intake form, solar score, and roof visualization" width="900">

**2. PV setup & configurator**: the roof-panel layout (per chosen variant) alongside the
PV configuration and indicative cost breakdown, comparing planning variants.

<img src="docs/assets/Screenshot%20from%202026-06-18%2014-00-15.png" alt="Roof panel layout and PV configuration with planning variants" width="900">

**3. Source-based assessment + PV-Chat**: a checklist (building permit, grid registration,
smart-meter obligation, Marktstammdatenregister, feed-in tariff) with the floating **PV-Chat**
widget answering free-form questions from the same grounded, source-cited engine.

<img src="docs/assets/Screenshot%20from%202026-06-18%2014-00-25.png" alt="Source-based checklist with grounded PV-Chat widget" width="900">

---

## 🎯 Objective

KI-PV-Assistent's objective is to give anyone planning a PV, storage, wallbox, or heat pump
project a source-based, traceable initial assessment instead of contradictory or hallucinated
information. Concretely, that means meeting Challenge 3's three mandatory requirements: every
answer must be source-based and citable (Req 1), derived from the user's specific project context
(Req 2), and clearly flagged as currently valid, announced, or outdated (Req 3).

---

## 💡 Solution

**Reliable, source-based knowledge base plus project context leads to deeply, but not
overwhelmingly, informed users.** This project's answer to the problem above: a **structured knowledge base**
instead of raw RAG. Every regulatory statement is a record with a source, a legal/version status,
and a validity flag (`valid` / `announced` / `expired` / `unclear`). A deterministic filter
matches the project's context against those records; the LLM's only job is to **phrase** the
answer from the records it was handed, citing every statement. Questions outside the knowledge
base are flagged as out of scope rather than answered from the model's own memory.

---

## 🏆 Features & Challenge Fit

| Feature | Challenge | Jury criterion |
|---|---|---|
| Structured, source-based knowledge base with validity flags | §1, **Req 3** | Technology / validation |
| Source-based answers with citations + source panel + "as of" date | §2, **Req 1** | Technology / problem understanding |
| Capture project context + **proactive follow-up questions** + project-specific matching | §3, **Req 2** | User focus |
| Deterministic technical initial assessment (tested) | §4 | Validation |
| Dashboard: form, measures, **object-centric house graphic**, map, checklist, score, next steps | §7 | Maturity / presentation |
| **AI ingestion** (raw text → rule drafts) | §1 | Technology / scaling |
| **"Questions for the specialist contractor"** | Task | User focus |
| AI roof potential analysis (vision, as a plausibility check) | Extension | Technology (wow) |
| PDF one-pager export | §8 | Maturity |
| Tooltips + persistent "not legally binding" notice | §6 | User focus |

**Concrete example context:** single-family house in **Braunschweig**, grid operator **BS|Netz**,
building law **Niedersachsen (NBauO)**.

### How the mandatory requirements are met

- **Req 1 – source-based answer:** example Braunschweig/BS|Netz → every statement with rule ID +
  source + legal status (source panel, "as of" date).
- **Req 2 – user input → project-specific:** the intake form feeds `ProjectContext`; the
  `applies_if` filter + the technical calculation derive project-specific statements.
- **Req 3 – valid vs. announced vs. outdated:** validity flag per rule; traffic-light display
  (e.g. feed-in tariff *valid*, reduction 08/2026 *announced*, 70% rule *outdated*).

### Meaningful use of AI (jury criterion 3)
1. **Grounded generation** – the LLM phrases answers only from verified sources, with citations, without external knowledge.
2. **Vision** – rough roof potential analysis from a photo (deliberately as a plausibility check, with uncertainties).
3. **Ingestion** – the LLM structures raw texts into rule drafts (scaling the knowledge base).

---

## 🏗️ Architecture

```
                    ┌─────────────────────────────┐
   User        ───▶ │   Next.js Dashboard (DE)     │
                    │  Form · Answer · Sources     │
                    └───────────────┬─────────────┘
                                    │ REST (JSON)
                    ┌───────────────▼─────────────┐
                    │      FastAPI Backend         │
                    │                              │
   Address ───────▶ │  geo  (Nominatim → NI/BS|Netz)│
                    │  retrieval (applies_if filter)│◀── Knowledge base: rules/*.yaml
   Question ──────▶ │  answer  (LLM, sources only)  │     (source, as of, valid/announced/outdated)
   Building data ─▶ │  assessment (deterministic)   │
   Roof photo ────▶ │  vision  (plausibility check) │── LLM via OpenRouter (DeepSeek / Qwen-VL),
                    │  ingest  (text → rule drafts) │   gated entirely by ENABLE_LLM
                    └─────────────────────────────┘
```

**Core principle: retrieval is deterministic, the LLM only phrases.** Retrieval (not the LLM)
decides *which* rules apply to a given project. That's what makes it traceable and testable,
and it's the basis for the valid/announced/outdated distinction. The LLM never answers from its
own knowledge; it only phrases prose over the rule set retrieval already selected, citing rule
IDs. With `ENABLE_LLM=false` (the default, see below), no OpenRouter call happens at all: the
backend serves pre-written cached answers where available, and otherwise a deterministic
template built directly from the matched rules' own statement text. Either way, every answer is
still source-based: nothing is ever invented.

See [`docs/architecture.md`](docs/architecture.md) for the full system + request-flow diagrams.

---

## ⚙️ Tech stack

- **Frontend:** Next.js 16 (App Router, TypeScript, Tailwind v4).
- **Backend:** Python FastAPI, managed with **uv**; Pydantic schemas; YAML knowledge base.
- **LLM (optional, off by default):** OpenRouter (OpenAI-compatible), gated by `ENABLE_LLM`.
  - Text/answers + ingestion: `deepseek/deepseek-v4-flash`
  - Vision (roof analysis): `qwen/qwen3-vl-32b-instruct`
- **Geodata:** Nominatim (geocoding) + a local postal-code→grid-operator table, no Google key
  needed for this part.
- **Bilingual (DE/EN):** language toggle in the UI (default German); answers, rules, assessment,
  and the one-pager are all rendered in the selected language.
- **Google Solar (optional):** with `GOOGLE_API_KEY` + `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`, the app
  auto-fills real roof azimuth/tilt/area/capacity from Google's `buildingInsights` and shows a
  satellite panel overlay + 3D building view. Without keys, `/api/solar` returns mocked building
  data and the roof-visualization card is simply not rendered (see Known limitations). See
  [`frontend/.env.example`](frontend/.env.example) and [`docs/credits.md`](docs/credits.md).
- **PV chatbot:** a floating chat widget for free-form questions, answered by the same grounded,
  source-cited `/answer` engine (no separate model). Integrated from a teammate's repo (credits).

---

## ▶️ Run it locally

### 1) Backend (port 8000)
```bash
cd backend
uv venv && uv pip install -e .
cp .env.example .env
uv run uvicorn app.main:app --reload --port 8000
```
Runs fully as-is, **with no API keys and no edits to `.env` needed**: `ENABLE_LLM` defaults to
`false`, so the backend never calls OpenRouter; `/answer` serves pre-written cached answers where
available and a deterministic rule-based template everywhere else. To turn on the live LLM agent,
set `ENABLE_LLM=true` and paste a real `OPENROUTER_API_KEY` into `.env`. With `ENABLE_LLM=true`
and no key, the app refuses to start with a clear error instead of failing silently.

### 2) Frontend (port 3000)
```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev      # http://localhost:3000
```
Also runs fully with an empty `.env.local`: `NEXT_PUBLIC_API_URL` defaults to
`http://localhost:8000`. The Google Solar/Maps keys follow the same optional pattern: without
`GOOGLE_API_KEY` / `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`, the roof satellite/3D view and real Google
building data are simply not shown; every other feature works unaffected. See
[`frontend/.env.example`](frontend/.env.example) for what each variable does and exactly what
happens when it's absent.

### Tests
```bash
cd backend && uv run pytest          # 30 tests: retrieval, geo, assessment, answer/anti-hallucination
```

---

## 🛠️ CLI-only tooling (not reachable from the running app)

Three things in `backend/` are developer tooling invoked manually, not live features exposed
through the API or UI:

- **`app/services/ingest.py`**: turns raw regulatory text into *candidate* KB rules via the LLM,
  for human review before merging into `rules/*.yaml`. Run with
  `uv run python -m app.services.ingest <file> --source-name "..." --as-of YYYY-MM-DD`.
- **`app/services/logbook.py`**: writes one JSON file per `/answer` call to `backend/logs/`
  (gitignored, not read by anything) as a debug/audit trail.
- **`backend/eval/`**: an offline answer-quality eval script (`eval_answers.py` +
  `gold_answers.json`), run manually, not part of any test suite or CI.

---

## ⚠️ Known limitations

- `langchain_agent.py`, the primary live-mode answer path, has **no automated test coverage**;
  only the deterministic/template fallback paths are tested.
- Grid-operator resolution is a small PLZ-prefix lookup table (`app/data/grid_operators.yaml`),
  focused on Braunschweig/BS|Netz, falling back to a generic placeholder everywhere else, not
  nationwide coverage.
- In the intake form, `battery`, `wallbox`, and `heatpump` measures are UI-disabled ("bald" /
  "soon"): **PV is the only selectable measure** right now, even though the backend rules and
  assessment logic support the others.
- `/vision/roof` (the roof-photo AI cross-check) exists as a working backend endpoint but has
  **no frontend entry point**: it's API-only; nothing in the UI calls it.
- In cached mode (`ENABLE_LLM=false`), the chat widget's own suggested questions have real,
  focused cached answers. A free-typed question that isn't cached falls back to a full listing of
  every rule currently relevant to the project, clearly labeled as such, not a targeted answer.
- Despite `leaflet` / `react-leaflet` being listed in `frontend/package.json`, there is currently
  no Leaflet/OpenStreetMap fallback map wired up anywhere in the frontend. Without a Google Maps
  key, the roof-visualization card is omitted entirely, not replaced by a keyless map.
- No authentication, no rate limiting, on any endpoint.
- Prototype scope: no legal advice, no complete professional planning, no binding economic
  feasibility, no live grid-connection processes, no real installer quotes. Numeric values (tariff
  rates, etc.) depend on the effective date. See [`docs/sources.md`](docs/sources.md).

---

## 🗂️ Repo structure

```
backend/   FastAPI: app/knowledge (rules/*.yaml + loader), app/services
           (geo, retrieval, answer, assessment, vision, ingest, llm), tests/ (pytest)
frontend/  Next.js dashboard + /onepager print page, components/, lib/
docs/      challenge/ (task), architecture.md (system diagrams), spec.md,
           sources.md (provenance log), demo-script.md, test-inputs.json (sample scenarios)
```

- [`docs/architecture.md`](docs/architecture.md): system + request-flow diagrams
- [`docs/test-inputs.json`](docs/test-inputs.json): ready-to-use test scenarios
- [`docs/evaluation-guide.md`](docs/evaluation-guide.md): step-by-step verification guide
- [`docs/manual-answer-check.md`](docs/manual-answer-check.md): worked line-by-line answer audit
- [`docs/sources.md`](docs/sources.md): provenance log for every rule in the knowledge base
- [`docs/credits.md`](docs/credits.md): third-party/teammate code this project builds on

---

*Prototype for the KI-Hackathon Energie '26. Source-based orientation, **not legally binding**.*
