# 10: OAS vs OWASP LLM Top 10

We started with something very simple:

- one agent
- GitHub issues
- internal documentation
- a summary

Nothing about that required a massive new security problem.

But then we gave the agent:

- tools
- credentials
- third-party components
- code execution
- memory
- another agent

Each useful capability created another trust boundary.

Now the OAS Top 10 stops looking like 10 unrelated AI problems.

It starts looking like one architecture.

---

## The connected model

```mermaid
flowchart TD
  A["Model reads malicious input"] --> B["Goal changes"]
  B --> C["Changed goal misuses a tool"]
  C --> D["Tool runs with identity and privilege"]
  D --> E["Tool may come from untrusted supply chain"]
  E --> F["Tool may execute code"]
  F --> G["Bad information persists in memory"]
  G --> H["One agent sends it to another agent"]
  H --> I["Failure cascades"]
  I --> J["Agent persuades human to approve"]
  J --> K["Agent behavior becomes untrusted"]
```

These are different risks.

But they are connected.

---

## Why do we need another top 10 if we already have OWASP LLM Top 10?

Because these lists operate at different layers.

They overlap.

Prompt injection still matters.

Sensitive information disclosure still matters.

Data poisoning still matters.

An agent still contains an LLM.

But once that LLM can:

- plan across several steps
- call tools
- inherit credentials
- write memory
- delegate to other agents
- continue operating without a person approving every step

we have security problems that are not only about the model anymore.

---

## Layer diagram

```mermaid
flowchart TD
  L1["Agentic application layer<br/>users, workflows, approvals, tasks"] --> L2["Agent runtime layer<br/>planning, tools, memory, multi-agent"]
  L2 --> L3["LLM model layer<br/>prompt injection, output risk, reasoning"]
  L3 --> L4["Data layer<br/>training, retrieval, memory, tools, metadata"]
```

---

## Overlap table

| OWASP LLM Top 10 concern | Agentic application concern |
|---|---|
| Prompt injection | ASI-01 Agent Goal Hijack |
| Sensitive information disclosure | ASI-02 Tool Misuse, ASI-03 Credential Abuse |
| Data poisoning | ASI-06 Memory and Context Poisoning |
| Insecure plugin design | ASI-02 Tool Misuse, ASI-04 Supply Chain |
| Excessive agency | ASI-02, ASI-03, ASI-05, ASI-07, ASI-08 |
| System prompt leakage | ASI-01, ASI-04, ASI-09 |
| Supply chain vulnerabilities | ASI-04 Agentic Supply Chain Vulnerabilities |

---

## The key difference

The OWASP LLM Top 10 is heavily focused on the model and its direct inputs/outputs.

The OAS Top 10 for agentic applications is about the systems connected to the model.

The model may be where the bad decision starts.

The real damage happens in the systems connected to it.

---

## Continue

[Next: Mental Model and Checklist](11-Mental-Model-and-Checklist)
