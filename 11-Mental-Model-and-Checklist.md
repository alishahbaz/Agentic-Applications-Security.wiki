# 11: Mental Model and Checklist

This page gives you a practical mental model and a checklist for designing agent systems.

---

## Core mental model

> **Treat the model as an untrusted planner.**

The model can:

- reason
- recommend
- decide which action it would like to take

But the model should not be the thing that decides whether that action is authorized.

The surrounding system must:

1. authorize
2. isolate
3. record
4. stop, when necessary

That is the boundary.

---

## One-page architecture

```mermaid
flowchart TD
  U["User / workflow"] --> A["Agent / LLM planner"]
  I["Untrusted data"] --> A
  A --> P["Policy engine"]
  P --> T["Tools / APIs"]
  T --> S["External systems"]
  A --> M["Memory"]
  A --> O["Other agents"]
  P --> L["Audit log"]
  P --> K["Kill switch"]
```

---

## Design checklist

### 1. Inputs

- [ ] Are user instructions separated from untrusted data?
- [ ] Are GitHub issues, logs, files, web pages, and emails labeled as untrusted?
- [ ] Are prompts structured and validated?
- [ ] Is there detection for objective changes?
- [ ] Is free-form untrusted text minimized?

### 2. Agent goals

- [ ] Is each agent task given an explicit allowed objective?
- [ ] Can the system detect when the agent drifts from the objective?
- [ ] Are unrelated tool requests blocked or flagged?
- [ ] Are agent outputs reviewed before high-impact actions?

### 3. Tools

- [ ] Does every tool call go through an external policy check?
- [ ] Are tools scoped by task, user, agent, and environment?
- [ ] Are destructive tools disabled by default?
- [ ] Are tool calls logged?
- [ ] Can tool access be revoked independently?

### 4. Credentials

- [ ] Does the agent use its own identity?
- [ ] Are credentials short-lived?
- [ ] Are permissions narrowly scoped?
- [ ] Are credentials tied to the current task?
- [ ] Can the agent be stopped without disabling the human user?
- [ ] Are long-lived secrets hidden from the model?

### 5. Supply chain

- [ ] Are MCP servers and third-party tools allowlisted?
- [ ] Are tool descriptions and prompts treated as supply-chain artifacts?
- [ ] Are versions pinned?
- [ ] Are changes to tools or descriptions detected?
- [ ] Is there provenance for agent components?

### 6. Code execution

- [ ] Is untrusted code run in an isolated sandbox?
- [ ] Is file system access limited?
- [ ] Is network access limited?
- [ ] Are developer credentials excluded from the sandbox by default?
- [ ] Is staging separated from production?
- [ ] Is there approval before the agent can leave the sandbox?

### 7. Memory

- [ ] Is memory treated as data, not trusted instructions?
- [ ] Does each memory item have provenance?
- [ ] Are agent-written memories reviewed before becoming high-impact?
- [ ] Can memory be versioned, inspected, and rolled back?
- [ ] Is user-controlled content restricted from long-term memory?
- [ ] Can poisoned memory be removed?

### 8. Inter-agent communication

- [ ] Are agent identities cryptographically verifiable?
- [ ] Are messages signed?
- [ ] Are messages fresh?
- [ ] Is replay prevented?
- [ ] Are messages bound to a task?
- [ ] Does the receiver validate the requested action?
- [ ] Is trust not automatically inherited between agents?

### 9. Cascading failures

- [ ] Are there limits on retries?
- [ ] Are there limits on fan-out?
- [ ] Are there budgets for actions?
- [ ] Are there circuit breakers?
- [ ] Are high-impact operations re-validated at the point of execution?
- [ ] Can the system stop a chain before it amplifies?

### 10. Human approval

- [ ] Does the approval screen show the actual action?
- [ ] Does it show the agent, user, task, and permissions?
- [ ] Does it show the exact command or API operation?
- [ ] Does it show the diff if code changed?
- [ ] Does it show data leaving the system?
- [ ] Does it show evidence, not just confidence?
- [ ] Are approvals time-limited?

### 11. Rogue agent response

- [ ] Can we disable the agent quickly?
- [ ] Can we revoke its credentials?
- [ ] Can we terminate active sessions?
- [ ] Can we block tool access?
- [ ] Can we quarantine the workload?
- [ ] Can we preserve enough audit data to understand what changed?

---

## Quick reference by risk

| Risk | First-line control |
|---|---|
| ASI-01 Agent Goal Hijack | Separate untrusted data from instructions and enforce task goals. |
| ASI-02 Tool Misuse | External policy checks on every tool call. |
| ASI-03 Credential Abuse | Short-lived, task-scoped, separately revocable agent credentials. |
| ASI-04 Supply Chain | Allowlist, pin, sign, and monitor agent components and tool metadata. |
| ASI-05 Code Execution | Sandbox untrusted code and limit file/network access. |
| ASI-06 Memory Poisoning | Treat memory as data with provenance, versioning, and rollback. |
| ASI-07 Inter-Agent Trust | Authenticate, sign, timestamp, task-bind, and re-authorize messages. |
| ASI-08 Cascading Failures | Use budgets, circuit breakers, fan-out limits, and kill switches. |
| ASI-09 Trust Exploitation | Show humans the actual action, not the agent’s confidence. |
| ASI-10 Rogue Agents | Provide fast disable, revoke, isolate, and audit capabilities. |

---

## Continue

[Next: Glossary](Glossary)
