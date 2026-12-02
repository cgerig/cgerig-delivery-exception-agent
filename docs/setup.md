# Setup Guide

## Requirements

- An n8n instance (cloud or self-hosted) with the AI nodes available
- The **Execute Command** node enabled, with Python 3 available (used by the customer and locker lookups)
- An OpenAI API key (or swap in another provider's Chat Model and Embeddings nodes)

## Data

The course dataset isn't included. To run the workflows, create files that match these schemas and upload them to your n8n instance.

**delivery_logs.csv**
`shipment_id, timestamp, status_code, status_description, customer_id, delivery_address, package_type, package_size, attempt_number, is_duplicate_scan`

**ground_truth.csv**
`shipment_id, is_exception, expected_resolution, expected_tone, should_escalate, ground_truth_reasoning`

**customers.db** (SQLite)
- `customers`: `customer_id, name, tier, preferred_channel, exceptions_last_90d, active_credit`
- `lockers`: `locker_id, address, zip_code, capacity_status, operating_hours, max_package_size`

**Playbook PDF**: your resolution policy. The agent prompts assume sections on failed attempts, address issues, damage, refusals, perishables, locker reroutes, an escalation matrix, and communication guidelines.

## Import order

1. Import `workflow_1_customer_profile_lookup.json` and `workflow_2_locker_availability.json`. Save and activate both.
2. Import `workflow_3_main_pipeline.json`. Open *Tool: Customer Profile Lookup* and *Tool: Locker Availability*, reselect Workflow 1 and Workflow 2 in the **Workflow** field (the JSON has `REPLACE_WITH_WORKFLOW_1_ID` / `REPLACE_WITH_WORKFLOW_2_ID` placeholders), and refresh **Workflow Inputs** so `customer_id`, `zip_code`, and `package_size` map correctly.
3. Import `workflow_4_evaluation_harness.json` and reselect Workflow 3 in *Run Main Pipeline* (`REPLACE_WITH_WORKFLOW_3_ID`).

## Configuration

- **File paths.** Replace `/data/YOUR_N8N_FILES_DIR/` in *Load Playbook Document* and *Load Delivery Log* (Workflow 3) and *Load Ground Truth File* (Workflow 4). The database lookups in Workflows 1 and 2 find `customers.db` on their own.
- **Credentials.** Add your OpenAI credential to *Resolution Chat Model*, *Evaluation Chat Model*, *Communication Chat Model*, *Judge Chat Model*, *Embeddings OpenAI (Ingestion)*, and *Embeddings OpenAI (Retrieval)*.
- **Structured output parsers.** The parser nodes ship with JSON schemas. n8n's parameter name for a manual schema has changed between versions; if a parser shows a config error after import, set **Schema Type** to **Define Below (JSON Schema)** and paste the schema back in.

## Running

- **One shipment:** open Workflow 3's chat and send a shipment ID such as `SHP-002`.
- **Full evaluation:** execute Workflow 4.

## Tuning

- *Check Revise Limit* caps the Resolution Agent ↔ Critic loop at 2 revisions.
- The keyword lists in *Screen Prompt Injection* and *Screen Routine Event* are starting points; extend them as new noise patterns appear.
- If the playbook changes, update the agent system prompts too. The playbook search index rebuilds on every run.
