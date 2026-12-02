# AI-Powered Last-Mile Delivery Exception Handling

![n8n](https://img.shields.io/badge/n8n-workflow%20automation-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991?logo=openai&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-in--memory%20vector%20store-0B7285)
![Multi-agent](https://img.shields.io/badge/Multi--agent-agent%20%2B%20critic-1F6FEB)
![Python](https://img.shields.io/badge/Python-SQLite%20lookups-3776AB?logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-rule%20engine-F7DF1E?logo=javascript&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-customer%20%26%20locker%20data-003B57?logo=sqlite&logoColor=white)

A multi-agent system, built in n8n, that handles failed and problem deliveries end to end. It reads raw, noisy delivery scans, filters out routine events, decides how to resolve each real exception (reschedule, reroute to a locker, hold, replace, or return), escalates to a supervisor only when policy requires it, and drafts a customer message in the right tone and channel. Every resolution and every message is checked by a separate critic agent before it is accepted, and every decision carries its rationale and playbook citations so it can be audited. Built as a capstone proof of concept for the UT Austin postgraduate program (delivered by Great Learning), low-code track.

---

## The Business Problem

In last-mile logistics, roughly **1 in 10 shipments** hits a delivery exception: a failed attempt, a bad address, a damaged box, a refused package, or a weather delay. Consumers stop shopping with a retailer after **just 2–3 failed deliveries**, so slow or inconsistent handling is a churn problem, not just an operations cost.

Most teams still triage these by hand. An operator reads messy driver notes, looks up the customer, checks a policy manual, picks an action, and writes a message, all under time pressure. Rigid rule engines can't weigh several factors at once: a VIP customer with a perishable package on a second failed attempt needs a very different response than a standard customer's first missed delivery.

The KPIs this affects:

- Exception resolution time (limited by manual triage throughput)
- Escalation accuracy (missed escalations, and unnecessary ones that waste supervisor time)
- Customer communication quality and personalization
- Cost per exception (reattempts, spoilage write-offs, unnecessary truck rolls)
- Customer retention and lifetime value

## How We Solved It

| Problem | How the system fixes it |
|---|---|
| Raw scan logs are noisy: duplicate scans and multiple rows per shipment | A consolidation step drops rows flagged as duplicate scans, keeps the highest attempt as the primary event, and folds earlier attempts into `prior_attempt_notes`, so each shipment reaches the agents as one clean event |
| Routine scans (delivered, scanned at depot) clutter the queue | A guardrail screens out routine status codes before any LLM is called, unless the driver note contains a warning word like "damage", "leak", or "late" |
| Policy decisions depend on many factors at once | A Resolution Agent reasons over the event, the customer profile tool, the locker availability tool, and the playbook rules encoded in its prompt |
| Supervisors get flooded, or miss the cases that matter | Escalation runs as a deterministic JavaScript rule engine based on the playbook's escalation matrix. AUTOMATIC triggers can never be overridden by an agent; DISCRETIONARY triggers are left to agent and critic judgment |
| LLM decisions can be wrong or ungrounded | A Critic agent checks every proposed resolution against the playbook (retrieved with RAG) and returns ACCEPT, ESCALATE, or REVISE. REVISE sends feedback back to the Resolution Agent, up to 2 times |
| Customer messages vary by who's on shift | A Communication Agent picks the channel by tier (VIP/Premium → email, Standard → SMS), sets tone, sizes the apology to severity, and mentions active service credits. A second Critic validates the message |
| Malformed or contradictory model output could slip through | A fail-closed guardrail catches contradictory output (e.g. "is an exception" with no resolution) and routes it to escalation rather than guessing |
| Decisions need to be auditable | Every final output carries a rationale, the escalation triggers fired, the tools used, playbook citations, and a validation trace with both critics' decisions and the revision count |
| Customer data exposure | The customer lookup tool drops the customer's name unless `include_pii` is explicitly requested; each tool returns only the fields the agent needs |

## Architecture

Four n8n workflows work together:

```mermaid
flowchart LR
    A[Raw delivery_logs.csv] --> B[Ingest & consolidate<br/>dedupe multi-row scans]
    B --> C{Guardrails<br/>prompt-injection screen<br/>routine-event screen}
    C -- routine / unsafe --> Z[Guardrail finalize]
    C -- actionable --> D[Escalation rule engine<br/>deterministic JS]
    D --> E[Resolution Agent]
    E <--> T1[Tool: Customer Profile Lookup<br/>Workflow 1]
    E <--> T2[Tool: Locker Availability<br/>Workflow 2]
    E --> F[Critic – Resolution]
    F <--> R[Tool: Playbook Search<br/>RAG over playbook PDF]
    F -- REVISE ≤2x --> E
    F -- ACCEPT / ESCALATE --> G{Is it an exception?}
    G -- no --> Y[Finalize – no message]
    G -- yes --> H[Communication Agent]
    H --> I[Critic – Communication]
    I --> J[Finalize – decision, message,<br/>rationale, validation trace]
```

| Workflow | Role | Nodes |
|---|---|---|
| [Workflow 1 – Customer Profile Lookup](workflows/workflow_1_customer_profile_lookup.json) | Tool sub-workflow. Given a `customer_id`, returns tier, preferred channel, exceptions in the last 90 days, and active credit. Redacts the name by default. | 3 |
| [Workflow 2 – Locker Availability](workflows/workflow_2_locker_availability.json) | Tool sub-workflow. Given a zip code and package size, returns lockers with an `eligible` flag and reason (size fit, capacity status). | 6 |
| [Workflow 3 – Main Pipeline](workflows/workflow_3_main_pipeline.json) | Ingestion, guardrails, escalation rules, Resolution Agent + Critic, Communication Agent + Critic, finalize. Runs from chat or from Workflow 4. | 43 |
| [Workflow 4 – Evaluation Harness](workflows/workflow_4_evaluation_harness.json) | Loads the ground-truth labels, runs Workflow 3 per shipment, scores reasoning coherence with an LLM judge, and computes the metrics. | 10 |

Node-by-node detail is in [docs/architecture.md](docs/architecture.md).

![Workflow 3 – main pipeline in n8n](docs/images/workflow3-main-pipeline.png)

## The Data

All data was provided by the course and is **not included in this repo** (see [What's not in this repo](#whats-not-in-this-repo)). Schemas are documented here so the workflows make sense.

| Source | What it holds |
|---|---|
| `delivery_logs.csv` | 13 raw scan rows across 10 shipments, including 2 duplicate scans and one shipment with multiple attempts. Columns: `shipment_id, timestamp, status_code, status_description, customer_id, delivery_address, package_type, package_size, attempt_number, is_duplicate_scan` |
| `customers.db` (SQLite) | `customers` table (12 rows): `customer_id, name, tier, preferred_channel, exceptions_last_90d, active_credit`. `lockers` table (6 rows): `locker_id, address, zip_code, capacity_status, operating_hours, max_package_size` |
| `exception_resolution_playbook.pdf` | Internal policy manual with 8 sections: failed attempts, address issues, damaged packages, refusals, perishable handling, locker reroutes, the escalation matrix, and communication guidelines. Used as the RAG corpus |
| `ground_truth.csv` | 13 labeled rows with the expected exception flag, resolution, tone, and escalation decision per shipment |

The 10 shipments cover 8 actionable exceptions (failed attempts, an address issue, damage, a refusal, a perishable weather delay) and 2 routine events that should be filtered as noise. 6 of the 8 exceptions should be escalated.

## Key Design Decisions

| Decision | Why |
|---|---|
| Escalation is a deterministic rule engine, not an LLM call | The playbook marks some escalations as mandatory (3rd failed attempt, VIP with ≥3 exceptions in 90 days, damaged perishable, perishable weather delay over 4 hours, suspected address fraud). Mandatory policy should never depend on model judgment, so these are hard-coded and passed to the agents as authoritative |
| Every agent is paired with a critic | A second model that checks the decision against retrieved policy catches mistakes the first one makes. In testing, the Resolution Critic caught exactly this (see [Results](#results-and-evaluation)) |
| Revision loop capped at 2 | Gives the agent a chance to fix a mistake without risking runaway cost or an endless loop; after 2 tries the case escalates |
| RAG for the critic, rules in the prompt for the agent | The Resolution Agent gets the core playbook rules in its system prompt so it decides fast; the Critic retrieves the actual policy text so its check is grounded in the source document |
| Guardrails run before any LLM call | Filtering routine events and screening for prompt-injection text in driver notes saves model calls and keeps untrusted text from steering the agents |
| Fail closed | Malformed or contradictory output is routed to escalation. A system fault is never mistaken for "no exception" |
| Customer and locker lookups are separate sub-workflows | Least privilege: the agent can only call a fixed tool with fixed inputs, not write its own queries, and each tool returns only what's needed |
| Self-locating database lookup | The hosted n8n environment stores uploaded files at a per-user path. The lookup scripts search for `customers.db` and confirm it has the required table, so the tools work without hard-coded paths |
| One model (gpt-4o-mini) across all roles, separate model nodes per role | Keeps cost low and behavior consistent, while letting each agent's calls and traces be inspected on their own |
| `tools_used` tracked on every output | Makes tool-call accuracy measurable in the evaluation harness |

## Results and Evaluation

The evaluation harness (Workflow 4) is built to score five dimensions against the ground truth: task completion rate, escalation accuracy, tool-call accuracy, reasoning coherence (LLM-as-judge, 1–5), and resolution/tone accuracy. End-to-end latency is planned but not yet computed inside the harness. Metric definitions are in [docs/evaluation.md](docs/evaluation.md).

**What has been verified so far:**

**1. A full traced run on shipment SHP-002** (2nd failed attempt, VIP customer with 5 exceptions in 90 days):

| Step | System output | Ground truth |
|---|---|---|
| Resolution Agent | RESCHEDULE | RESCHEDULE |
| Escalation | Critic returned **ESCALATE**: the agent's recommendation missed the mandatory VIP escalation trigger, and the critic flagged it | Escalate: YES |
| Communication | FORMAL email, mentions the customer's $15 active credit | FORMAL |
| Critic – Communication | ACCEPT | — |

This run shows the critic layer doing its job: the first agent got the action right but under-escalated, and the critic corrected it using the escalation matrix.

![Critic – Resolution returning ESCALATE on SHP-002](docs/images/shp-002-critic-escalate.png)

**2. An evaluation-harness smoke test.** One run of Workflow 4 produced a scored result for 1 shipment (SHP-001, a routine delivery that should be filtered as noise). It was classified correctly, with tool-call match and a coherence score of 5/5. Escalation accuracy was not applicable for that shipment.

**Not yet available:** a complete 10-shipment evaluation run. The aggregate results slide in the final presentation was left blank, and in the recorded harness run 10 cases went into the main pipeline but only 1 scored result came out. No aggregate accuracy figures are claimed here until a full run is recorded.

## Challenges & How We Fixed Them

| Problem | Symptom | Root cause | Fix |
|---|---|---|---|
| Tool workflows couldn't find the database | Customer and locker lookups returned "customers.db not found" | The hosted n8n environment stores uploaded files under a per-user directory, not the fixed paths the scripts checked | Rewrote both lookups to glob for `customers.db` across likely locations and accept a file only if it contains the required table (`customers` or `lockers`) |
| Customer lookup returned "not found" for valid IDs | The agent called the tool, but no profile came back | The agent sometimes passed the ID wrapped in stray quotes, or the trigger passed an unresolved `null` | Strip whitespace and quotes from the input, reject `null`/`none`/`undefined` with a clear message, and retry the query case- and whitespace-insensitively |
| Tool errors were hard to debug | Errors came back as a bare message with no context | The debug field returned only the error string | The error path now returns the full diagnostic object: paths tried, tables found, the raw and cleaned ID, row count, and sample IDs |
| Workflows didn't connect after import | Tool nodes and the evaluation harness couldn't call their sub-workflows | n8n assigns new workflow IDs on import, so references in exported JSON break | Shipped the JSON with explicit `REPLACE_WITH_WORKFLOW_n_ID` placeholders and documented the re-link step in the setup guide |
| Escalation rule engine got inconsistent input | Rules could miss fields depending on how the node was called | `consolidated_event` arrived as an object from one path and as a stringified JSON from another | The rule engine reads fields from either the top level or the nested event, and parses the event if it arrives as a string |

## Business Recommendations

- **Pilot behind one region's live delivery feed.** The consolidation logic already expects noisy, duplicated rows, so the CSV loader can be swapped for a webhook or polling connector.
- **Keep mandatory escalation in code.** Deterministic triggers guarantee policy compliance and are easy to audit; leave only the judgment calls to the agents.
- **Use the critic outputs as a QA signal.** How often critics return REVISE or ESCALATE is a direct read on where the agents and the playbook disagree, and where prompts or policy need work.
- **Track supervisor load as a KPI.** The system is designed to escalate only when policy requires it; measuring escalations per 100 exceptions before and after rollout would show whether it delivers.

## Next Steps

- Run and record the full 10-shipment evaluation, then fix whatever stops the harness from returning all 10 results.
- Add start and end timestamps around the agent and critic loop so end-to-end latency is reported as the fifth KPI.
- Write every finalize path to a persistent audit log (append-only JSONL or a database table).
- Grow the test set beyond 10 curated scenarios and broaden the exception taxonomy.
- Index region-specific playbook sections and locker networks for multi-region rollout.

## How to Run It Yourself

You need an n8n instance (cloud or self-hosted) that allows the **Execute Command** node with Python 3, and an OpenAI API key.

1. **Get data in the same shape.** The course data isn't included. Create your own `delivery_logs.csv`, `ground_truth.csv`, `customers.db`, and a playbook PDF using the schemas in [The Data](#the-data), and upload them to your n8n instance.
2. **Import Workflows 1 and 2**, then save and activate each.
3. **Import Workflow 3.** In the two Tool nodes (*Tool: Customer Profile Lookup*, *Tool: Locker Availability*), reselect Workflow 1 and Workflow 2 to replace the `REPLACE_WITH_WORKFLOW_n_ID` placeholders, then refresh the workflow inputs.
4. **Import Workflow 4** and reselect Workflow 3 in the *Run Main Pipeline* node.
5. **Fix file paths.** Replace `/data/YOUR_N8N_FILES_DIR/` in *Load Playbook Document*, *Load Delivery Log* (Workflow 3) and *Load Ground Truth File* (Workflow 4) with your upload location.
6. **Add your OpenAI credential** to every Chat Model and Embeddings node.
7. **Run it.** Open Workflow 3's chat and send a shipment ID (e.g. `SHP-002`) to process one shipment, or execute Workflow 4 to evaluate all of them.

Full setup notes, including structured-output parser troubleshooting, are in [docs/setup.md](docs/setup.md).

## Skills Demonstrated

- **Multi-agent system design:** agent + critic pairs, revision loops, fail-closed routing
- **Retrieval-augmented generation:** chunking, embedding, and retrieving policy text to ground agent decisions
- **Prompt engineering:** role prompts that encode business policy, tool-call discipline, and structured JSON output
- **Workflow automation in n8n:** sub-workflows as agent tools, structured output parsers, branching and guardrails
- **Rule-based decision logic:** turning a policy manual's escalation matrix into deterministic code
- **LLM evaluation:** ground-truth scoring, LLM-as-judge coherence, tool-call accuracy
- **Data handling:** deduplicating and consolidating noisy event logs; SQLite lookups in Python
- **Responsible AI:** PII redaction, least-privilege tools, prompt-injection screening, audit trails
- **Business translation:** tying the system to operational KPIs and a rollout recommendation

## What's Not in This Repo

| Left out | Why |
|---|---|
| `delivery_logs.csv`, `ground_truth.csv`, `customers.db`, `exception_resolution_playbook.pdf` | Course-provided dataset and policy document |
| Project brief, rubric, presentation template, and sample solution approach guide | Course-owned material |
| The full presentation deck | Its aggregate-results slide is still a placeholder; the screenshots from it are in [docs/images](docs/images) instead |

## Repo Structure

```
├── README.md
├── workflows/
│   ├── workflow_1_customer_profile_lookup.json
│   ├── workflow_2_locker_availability.json
│   ├── workflow_3_main_pipeline.json
│   └── workflow_4_evaluation_harness.json
└── docs/
    ├── architecture.md
    ├── evaluation.md
    ├── setup.md
    └── images/
```

---

**Caden Gerig** · [GitHub](https://github.com/cgerig)
