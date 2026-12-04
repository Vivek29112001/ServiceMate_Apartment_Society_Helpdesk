# V11 architecture

```mermaid
flowchart TD
 A[CLI __main__.py] --> B[agent.ServiceMate.handle_turn]
 W[Browser web_ui.html] --> X[web.py local HTTP server]
 X --> B
 B --> C[budget.build_context]
 C --> D[planner.RuleBasedPlanner or OpenAICompatiblePlanner]
 D --> E[models.Action validation]
 E --> B
 B --> F[tools.ServiceTools]
 F --> G[(store.Store SQLite: facilities, dues, bookings, complaints)]
 B <--> H[(SQLite sessions, pending_actions, memories, episodic_memories)]
 C --> I[logging.EventLogger JSONL]
 D --> I
 F --> I
```

Read-only dues: direct tool workflow. Booking: availability -> user confirmation -> validated transactional write -> reply from observed result. Error: stop or retry transient tool failure up to three attempts; never fabricate success. Multi-request queue is limited to three actions. SQLite rather than a vector database fits a small typed synthetic workload. Application handle is trusted only for synthetic tests, not production authentication. Tool payloads are not supplied with customer identity by model. Budget selection keeps workflow state and current request mandatory; optional memory and non-personal history markers are pruned. The planner is not an autonomous general-purpose agent: control is deterministic and only optional intent extraction is model-based.

Browser entry point: `servicemate/web_ui.html` -> `servicemate/web.py` -> `ServiceMate.handle_turn`. Groq-first startup calls `check_groq.check`; `planner._groq_completion` uses the official SDK. Only synthetic accounts and loopback hosting are supported. `budget.build_context` selects context before model calls; conservative UTF-8 byte counting plus framing allowance is not an exact tokenizer. Provider-reported usage is checked and logged after calls. `evaluate.py` separates fallback from actual successful calls.
