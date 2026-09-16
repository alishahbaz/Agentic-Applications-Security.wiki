# 08: ASI-08 — Cascading Failures

Now go back to the original poisoned GitHub issue.

It changes the triage agent’s goal.

The triage agent queries something it should not.

It writes a bad conclusion into memory.

Then it sends a recommendation to the release agent.

The release agent trusts it.

It changes code.

A deployment workflow runs.

Maybe another monitoring agent sees the resulting errors and begins taking corrective actions of its own.

The original problem was one malicious input.

The final impact is spread across several agents and systems.

That propagation is **ASI-08: Cascading Failures**.

---

## ASI-08 is about propagation, not always the root cause

OAS makes an important distinction:

> ASI-08 is not necessarily the vulnerability that started the incident.

The initial problem may have been:

- poisoned memory
- a compromised tool
- an insecure agent message
- a misconfigured credential
- a malicious issue
- a supply-chain change

ASI-08 describes what happens when that failure propagates and gets amplified across the system.

---

## Diagram: cascade

```mermaid
flowchart TD
  M["Poisoned GitHub issue"] --> T["Triage agent changes goal"]
  T --> M2["Writes bad memory"]
  T --> R["Sends bad deployment recommendation"]
  R --> D["Deployment runs"]
  D --> MO["Monitoring agent reacts"]
  MO --> X["Further automated actions"]
```

---

## Why multi-agent systems amplify risk

In a single-agent system, a bad decision may be limited to one tool or one output.

In a multi-agent system, a bad decision can become:

- a tool call
- a database write
- a memory update
- a message to another agent
- a deployment
- an alert response
- a corrective action
- another memory update
- another agent’s action

Each step can amplify the previous step.

The system starts to behave like an automated workflow that does not stop to re-evaluate whether the original premise is still valid.

---

## Controls for cascading failures

| Control | Purpose |
|---|---|
| Boundaries between steps | Prevent automatic propagation of trust. |
| Limit retries | Prevent loops that amplify errors. |
| Limit fan-out | Prevent one agent from triggering many downstream agents. |
| Action budgets | Limit how much an agent or workflow can spend, send, change, or delete. |
| Circuit breakers | Stop automated actions when conditions become unsafe. |
| Re-validate high-impact operations | Check again at the point where the action happens. |
| Task-scoped authority | Prevent trust from being inherited across unrelated tasks. |
| Kill switch | Stop the chain before every downstream agent joins in. |
| Human approval for high impact | Require a person to approve critical actions. |
| Observability | Understand which agent caused which downstream action. |

---

## Important rule

Do not assume:

> Agent A approved something, so Agent B should automatically inherit that trust.

Trust should not cascade automatically.

Each high-impact step should be checked again.

---

## Continue

[Next: ASI-09/10: Trust Exploitation and Rogue Agents](09-ASI-09-10-Trust-Exploitation-and-Rogue-Agents)
