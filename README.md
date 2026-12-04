# Start here — consolidated Groq web release

This is the full updated Group 118 project, not a patch. Use a fresh extraction. The supplied PDF is the previous team report draft; do not treat it as a final report for this release. The latest offline run is `logs/consolidated_offline.jsonl` with summary `artifacts/consolidated_offline.json`. Seven mocked adapter tests are recorded in `artifacts/groq_adapter_mock_tests.txt`. They are NOT authenticated model runs.

```cmd
python -m pip install -r requirements.txt
copy .env.example .env
```

Fill `GROQ_API_KEY` in `.env`, then:

```cmd
python -m servicemate.check_groq
python -m servicemate.web
```

Open http://localhost:8000. See [GROQ_SETUP.md](GROQ_SETUP.md) and [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md). For the offline suite and mocked tests use `python -m servicemate.evaluate --log logs/local_check.jsonl --summary artifacts/local_check.json` and `python -m unittest discover -s tests -v`.

# ServiceMate — Group 118 / V11

BITS Pilani WILP AIMLCZG521, Group Assignment 1. Apartment society helpdesk; special challenge: small context window (3,000 tokens total, 400 reserved for reply).

## Run the offline CLI (Python 3.11+, standard library only)
Extract the ZIP and open a terminal in `repository/`. Use a **new** SQLite file; the earlier Office Facilities database is incompatible.

```sh
python -m servicemate --offline --db data/v11.sqlite --log logs/demo.jsonl
```
Enter the synthetic handle `demo-resident` (only this CLI demo account gets a seeded INR 2,500 dues record). Example conversation:

```
Check my maintenance dues
Check Clubhouse availability on 2026-12-22 at 10:00
Book Clubhouse on 2026-12-22 at 10:00
yes
Create a complaint for water leak in Lobby facility
yes
Remember that I prefer morning clubhouse
yes
What do you remember about me?
Forget my preference
/quit
```
Other synthetic handles have no dues record unless seeded. Booking slots last one hour; start at :00 or :30 between 08:00 and 17:00. Lobby and Lift are complaint-only locations. These are chosen synthetic business rules, not real society policy. The CLI handle is not production authentication.

## Reproduce evaluation
```sh
python -m servicemate.evaluate --log logs/recheck.jsonl --summary artifacts/recheck.json
python -m servicemate.evidence --output artifacts/recheck_supplemental
```
Use new paths each time. `data/test_plan.json` is the fixed 39-case V11 workload. `logs/v11_run_01.jsonl` and `artifacts/v11_run_01.json` are the actual final offline run and derived summary. Supplemental evidence uses fresh subprocesses on simulated session dates (not separate real calendar days). The previous office run is archived outside the V11 package and must not be used for V11 results.

## Context budget (V11)
`budget.py` prioritizes system prompt, current request and workflow state, then saved facts and recent non-personal turn markers. Optional blocks that do not fit are omitted; oversized mandatory content is refused. Every nonempty turn logs input_bound, reply_reserve, cut block labels, strategy and budget_status; no raw messages in logs. `input_bound` counts UTF-8 bytes plus 128 units for chat framing: a conservative bound for byte-based tokenizers, **not measured model tokens or a provider-independent guarantee**. Live requests cap generation at 400 and check returned usage; actual model framing and tokenizer must be validated in the real-model experiments. CLI replies are deterministic templates, not model-generated. Long-term facts are not copied into raw transcript history. See supplemental comparison of priority vs history-first.

## Live LLM evaluation (not yet performed)
Copy `.env.example` to `.env` or set the environment variables using your shell. Never put a real key into Git. Example in PowerShell:
```powershell
$env:SERVICEMATE_API_KEY = "<your key>"
$env:SERVICEMATE_BASE_URL = "<compatible endpoint ending in /v1>"
python -m servicemate.evaluate --planner llm --model <model-id-1> --prompt v1 --log logs/m1v1.jsonl --summary artifacts/m1v1.json
python -m servicemate.evaluate --planner llm --model <model-id-1> --prompt v2 --log logs/m1v2.jsonl --summary artifacts/m1v2.json
python -m servicemate.evaluate --planner llm --model <model-id-2> --prompt v2 --log logs/m2v2.jsonl --summary artifacts/m2v2.json
```
Select two accessible models with Chat Completions JSON support and verify tokenizer/overhead. The adapter uses temperature 0.1 and max_tokens 400. Evaluate fallback separately from LLM success; fallback may mask model mistakes. Review prompt logs, actual usage, latency and quality, compare generation settings and optimization; complete the report with measured results, not estimates presented as observations.

## Repository map
- `agent.py`: dialogue manager, confirmation and bounded action queue.
- `planner.py`, `models.py`, `prompts/`: rule and optional structured-output LLM planners.
- `tools.py`, `store.py`: logged tool boundary, SQLite records, validation and memory.
- `budget.py`: V11 context selection and rejection.
- `evaluate.py`, `evidence.py`: reproducible fixed workload and supplemental checks.

## Submission status
Correct domain and V11 offline implementation tested. Still required: actual LLM experiments and token verification, ReAct baseline and full memory/quality/cost comparisons, real Prayogshala screenshots, faculty-accessible GitHub repository and `assignment-1` tag, all four BITS IDs and their genuine commits/reviews, 12–20 minute Microsoft Stream recording and links, final report. See `SUBMISSION_CHECKLIST.md`. AI assistance: initial scaffold used Codex; ChatGPT adapted and tested V11 and prepared the report draft. Each student must independently review, contribute and explain their work.

## GitHub repository

https://github.com/Vivek29112001/ServiceMate_Apartment_Society_Helpdesk

Repository URL supplied by the team; source upload and assignment-1 tag remain pending.

## Browser UI (local demo)

Run from repository root with Python 3.11+ (no extra packages):

```sh
python -m servicemate.web --offline
```
Open http://127.0.0.1:8000. The web UI uses a separate `data/web_demo.sqlite` by default; to use another synthetic database, specify `--db`. Use the account dropdown, quick requests, confirmation buttons and context/trace panel. Start a new session to test persistent memory. The local server binds only to loopback; account selection is a demonstration, not authentication. Do not expose it to the public internet or use real personal data. Stop with Ctrl+C.

For Groq, install `python -m pip install -r requirements.txt`, copy `.env.example` to `.env` and fill `GROQ_API_KEY` locally; the app now loads this simple KEY=value file automatically. Shell variables take precedence. Then run `python -m servicemate.web --llm`. The official Groq Python SDK is used. GPT-OSS 20B and 120B are suggested models, subject to your provider access. The adapter caps generation (including reasoning for Groq GPT-OSS) at 400 and uses low reasoning effort for those models. Live provider calls have NOT been verified here; the interface shows LLM success, fallback, or no model call each turn. Use real model run logs for assignment metrics, never count offline fallback as a successful LLM call. `.env` is excluded by `.gitignore`; never put keys in a frontend, GitHub or screenshots.

For deployment evidence, include the browser UI and `servicemate/web.py` in the architecture diagram and capture genuine Prayogshala screenshots. This package retains the previous report draft; update it with your actual frontend and live-run evidence. AI assistance: ChatGPT added the local web interface and environment loader.

## Groq-first web startup
See [GROQ_SETUP.md](GROQ_SETUP.md) for exact Windows setup, connection diagnostics and experiment commands. The web server now requires a successful live probe by default; use --offline explicitly for offline demonstrations. GROQ_API_KEY is supported in .env.
