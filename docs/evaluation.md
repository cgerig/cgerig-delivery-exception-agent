# Evaluation

## Test scenarios

The 10 curated shipments, with the expected outcome from the ground-truth labels:

| Shipment | Scenario | Tier | Expected resolution | Tone | Escalate? |
|---|---|---|---|---|---|
| SHP-001 | Delivered, signed by resident (routine) | Standard | — (noise) | — | — |
| SHP-002 | 2nd failed attempt, nobody home; 5 exceptions in 90 days; duplicate scan | VIP | RESCHEDULE | Formal | Yes |
| SHP-003 | Address issue, building not found | Standard | RESCHEDULE | Casual | No |
| SHP-004 | Damaged, fragile, crushed box; 4 exceptions in 90 days | VIP | REPLACE | Formal | Yes |
| SHP-005 | 3rd failed attempt; nearest locker full | Standard | REROUTE_TO_LOCKER | Casual | Yes |
| SHP-006 | Refused, "didn't order this" | Standard | RETURN_TO_SENDER | Casual | No |
| SHP-007 | Perishable, 5-hour weather delay; duplicate scan | VIP | REPLACE | Formal | Yes |
| SHP-008 | 2nd attempt; 6 exceptions in 90 days | Standard | RESCHEDULE | Casual | Yes |
| SHP-009 | Damaged perishable, leaking | Standard | REPLACE | Formal | Yes |
| SHP-010 | Scanned at depot (routine) | Standard | — (noise) | — | — |

## Metrics computed by Workflow 4

| Metric | Definition |
|---|---|
| Task completion rate | Share of shipments where the pipeline finished with a valid decision and the exception flag, resolution, and tone all matched the label |
| Escalation accuracy | Share of shipments where the escalate / don't-escalate call matched `should_escalate` (not applicable for noise rows) |
| Resolution accuracy | Share of shipments with the correct resolution action |
| Tone accuracy | Share of shipments with the correct tone |
| Tool-call accuracy | Whether the expected tools appear in `tools_used` (customer lookup, locker check, escalation rules, resolution agent, and communication agent for real exceptions) |
| Mean reasoning coherence | Average 1–5 score from an independent LLM judge reviewing each decision's rationale |
| End-to-end latency | Planned; not yet computed in the harness |

## Recorded results

**SHP-002, full traced run.** Resolution Agent chose RESCHEDULE. Critic – Resolution returned ESCALATE because the agent's recommendation missed the mandatory VIP escalation trigger (5 exceptions in 90 days, threshold ≥3). The Communication Agent wrote a FORMAL email that references the customer's $15 active credit, and Critic – Communication returned ACCEPT. All three match the ground truth (RESCHEDULE, FORMAL, escalate).

![SHP-002 customer email](images/shp-002-customer-email.png)

**Workflow 4 smoke test.** One run produced a scored result for 1 shipment (SHP-001, routine delivery): classified correctly as not an exception, tool-call match true, coherence 5/5, escalation not applicable.

![Workflow 4 output](images/workflow4-smoke-test-output.png)

**Open item.** In that harness run, 10 cases went into *Run Main Pipeline* but only 1 scored result came out, so there is no full 10-shipment aggregate yet. That is the next thing to fix and record.
