---
type: brief
---

# Tenant Mix Optimizer

> **Started as a Google Cloud Rapid Agent Hackathon entry (June 2026), paused after Day 8, never
> submitted.** Now a live, ongoing project — the working half stayed up and is still served (see
> Architecture below); the rest was deliberately not built rather than rushed.

An AI agent that ranks shopping-centre tenants by lease-exit risk (Cox proportional-hazards
survival analysis) and recommends an intervention from a fixed ladder (monitor < renew <
renegotiate < replace) — read-only recommendations today, not an outreach-drafting or
approval-workflow product.

---

## Architecture

```
MongoDB Atlas (tenant data)
        │
        ▼
   agent-tools-mcp (Cloud Run)
        │
        ├── query_tenants tool ────────► cox-ph-predict (Cloud Run) — Cox PH hazard scorer
        └── recommend_intervention tool
```

Live services, `australia-southeast1`, Cloud Run, all scale-to-zero. The orchestration layer
above these tools is mid-swap: the original Google Agent Designer console integration is being
retired in favour of a plain Python/`claude-sonnet-5` manual tool-use loop calling the same two
tools — not yet finished, so this diagram deliberately stops at the tool layer, which is the part
that's actually stable.

**Deliberately not built:** an outreach-drafting tool, a human-in-the-loop approval step, and
anything that writes back to MongoDB. The product today ranks and recommends; it does not act.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Agent runtime | in transition — see Architecture above |
| LLM | Gemini 2.0 Flash / Pro (current orchestration) |
| Database | MongoDB Atlas M0 (free tier) |
| Survival model | Python `lifelines` for fitting; a lifelines-free ~11 KB serving artefact (plain coefficients, no runtime dependency) |
| Backend tools | Python 3.11, Google Cloud Run |
| Secrets | Google Secret Manager |
| Infrastructure | Google Cloud (project: `rapid-agent-tenant-mix`) |

---

## Setup

### Prerequisites

- Python 3.11 (matches the Cloud Functions deploy runtime)
- Google Cloud SDK (`gcloud`)
- MongoDB Atlas account with M0 cluster
- `gh` CLI (optional, for repo management)

### 1. Clone, create a virtual environment, and install

```bash
git clone https://github.com/grant-wright/tenant-mix-optimizer.git
cd tenant-mix-optimizer

# Create an isolated environment so this project's deps stay off the system Python
python -m venv .venv

# Activate it:
#   Windows (PowerShell):  .venv\Scripts\Activate.ps1
#   Windows (cmd):         .venv\Scripts\activate.bat
#   macOS / Linux:         source .venv/bin/activate

pip install -r requirements.txt
```

> The `.venv/` folder is gitignored — each machine creates its own. If you skip
> activation, prefix commands with the venv's interpreter, e.g.
> `.venv\Scripts\python.exe scripts/generate_synthetic_data.py`.

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env with your real credentials
```

### 3. Google Cloud setup

```bash
# Run the setup script (requires gcloud auth first)
pwsh scripts/gcp_setup.ps1
```

### 4. Seed MongoDB

```bash
python scripts/mongo_setup.py
```

---

## Run

The two live tools (`query_tenants`, `recommend_intervention`) are callable directly against
`agent-tools-mcp` on Cloud Run — see `services/agent_tools_mcp/README.md` for the endpoint and
call shape. There is no packaged CLI or UI entry point yet; a Streamlit UI was scoped but not
built (high demo value, judged low engineering signal for the effort — see the private planning
docs).

---

## Demo video

Not recorded — the project paused before Day 13. No video exists.

---

## Licence

[MIT](LICENSE)
