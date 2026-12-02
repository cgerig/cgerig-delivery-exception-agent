# Architecture – Node by Node

All four workflows were built in n8n. Every reasoning step uses OpenAI `gpt-4o-mini`, set up as separate Chat Model nodes per role (Resolution, Evaluation/Critics, Communication, Judge). The playbook is embedded with OpenAI embeddings into an in-memory vector store.

## Workflow 1 – Customer Profile Lookup (tool)

![Workflow 1](images/workflow1-customer-profile-lookup.png)

| Node | What it does |
|---|---|
| When called by Agent | Receives `customer_id` and an optional `include_pii` flag from the calling agent |
| Look up Customer (Execute Command) | Python script that finds `customers.db` (confirming it has a `customers` table), cleans the incoming ID, queries the profile, retries case-insensitively, and returns detailed diagnostics if nothing is found |
| Format and Redact PII | Returns `customer_profile` (tier, preferred channel, exceptions in last 90 days, active credit). Drops `name` unless `include_pii` is `true`. Adds a `db_debug` field for troubleshooting |

## Workflow 2 – Locker Availability (tool)

![Workflow 2](images/workflow2-locker-availability.png)

| Node | What it does |
|---|---|
| When called by Agent | Receives `zip_code` and `package_size` |
| Query Lockers (Execute Command) | Python script that finds the database with a `lockers` table and returns lockers in that zip code |
| Parse Locker Rows → Split Lockers | Turns the result into one item per locker |
| Apply Eligibility Rules | Flags each locker `eligible` true/false with a `reason` (package size vs. `max_package_size`, `capacity_status` FULL/LIMITED/OPEN) |
| Aggregate Lockers | Returns the list to the agent |

## Workflow 3 – Main Pipeline

![Workflow 3](images/workflow3-main-pipeline.png)

**Triggers.** *When chat message received* (send a shipment ID) or *Run from Eval* (called by Workflow 4).

**Playbook ingestion (RAG).** *Load Playbook Document* → *Default Data Loader* → *Recursive Character Text Splitter* → *Embeddings OpenAI (Ingestion)* → *Playbook Vector Store*. The index is rebuilt on every run, so edits to the playbook are picked up automatically.

**Log ingestion and consolidation.**

| Node | What it does |
|---|---|
| Load Delivery Log → Extract Log Rows | Reads the CSV |
| Select Target Shipment → Filter Target Shipment | Keeps only rows for the requested shipment |
| Aggregate Shipment Rows → Shape Runtime Input | Groups all of that shipment's rows |
| Preprocess + Consolidate | Drops duplicate scans, keeps the highest attempt as the primary event, folds earlier attempts into `prior_attempt_notes`, parses the zip code, initializes the revision counter |

**Guardrails.**

| Node | What it does |
|---|---|
| Screen Prompt Injection | Checks driver notes for phrases like "ignore previous instructions" or "reveal your instructions" |
| Screen Routine Event | Filters `DELIVERED`, `IN_TRANSIT`, `OUT_FOR_DELIVERY`, `SCANNED` unless the note contains a warning word (damage, leak, late, missing, fraud, etc.) |
| Guardrail Finalize | Standard output for filtered or blocked events |

**Escalation rule engine** (*Evaluate escalation rules*, JavaScript). Based on the playbook's escalation matrix:

- AUTOMATIC: 3rd failed attempt; VIP with ≥3 exceptions in 90 days; damaged perishable; perishable weather delay over 4 hours; address issue suggesting fraud (vacant, demolished, construction site, empty lot)
- DISCRETIONARY: Standard customer with >5 exceptions in 90 days; Premium customer with a perishable in a weather delay

The result (`triggers`, `has_automatic`) is passed to the agents as authoritative.

**Resolution loop.**

| Node | What it does |
|---|---|
| Resolution Agent | Decides `is_exception` and one action (RESCHEDULE, REROUTE_TO_LOCKER, HOLD_AT_DEPOT, REPLACE, RETURN_TO_SENDER). Calls the customer and locker tools at most once each and never overrides an AUTOMATIC trigger. Output enforced by a structured output parser |
| Catch Contradictory Output | Catches "is an exception" with no resolution and routes it to escalation |
| Critic – Resolution | Retrieves the relevant playbook text with *Tool: Playbook Search* and returns ACCEPT, ESCALATE, or REVISE with rationale and `playbook_support` citations |
| Route Critic Decision | ACCEPT → *Accept Resolution*; ESCALATE → *Mark Escalated*; REVISE → *Check Revise Limit* |
| Check Revise Limit → Increment and Feedback | Sends critic feedback back to the Resolution Agent, up to 2 revisions, then escalates |
| Resolution Decided | Merges the accepted or escalated decision |

**Communication.**

| Node | What it does |
|---|---|
| Is It An Exception? | Non-exceptions go to *Finalize – No Message* |
| Communication Agent | Drafts the notification: channel by tier, tone, what happened, what's being done, timeline, an apology proportional to severity, and service-credit language when relevant. Includes locker address and hours for reroutes |
| Critic – Communication | Validates tone, channel, and required content |
| Finalize – Main Output | Standard output: decision, message, rationale, escalation triggers, tools used, and a `validation_trace` with both critics' decisions and the revision count |

## Workflow 4 – Evaluation Harness

![Workflow 4](images/workflow4-evaluation-harness.png)

| Node | What it does |
|---|---|
| Load Ground Truth File → Extract Ground Truth Rows | Reads the labels |
| Build cases | One test case per shipment |
| Run Main Pipeline | Calls Workflow 3 for each case |
| Coherence Judge (+ Judge Chat Model, Coherence Parser) | LLM-as-judge scores each decision's reasoning 1–5 |
| Combine Prediction and Coherence | Joins prediction, label, and score |
| Evaluate All (metrics) | Computes the summary and per-shipment metrics (see [evaluation.md](evaluation.md)) |
