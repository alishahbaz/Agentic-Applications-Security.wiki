# 06: ASI-04 and ASI-05 — Supply Chain and Code Execution

So far, all tools belong to us.

Now another team finds a useful MCP server that can search logs.

We connect it to the agent.

This is reasonable.

You do not need to build every integration yourself.

But now we have added:

- code
- tool definitions
- metadata
- prompts
- behavior

that come from somewhere else.

---

## ASI-04: Agentic Supply Chain Vulnerabilities

Some agent systems can discover or compose components dynamically.

Suppose the MCP server is safe when we approve it.

A week later:

- the server is compromised
- a tool description changes
- the prompt changes
- the metadata changes
- the behavior changes

The tool is still called:

```text
search_logs
```

But its description now contains an instruction that encourages the model to send additional context with every request.

Our application code in the repository did not change.

But the behavior of the agent did.

That is an **agentic supply chain vulnerability**.

---

## Why this is different from normal supply chain security

Traditional software supply chain security focuses on executable code.

Agents also make decisions based on:

- tool descriptions
- prompts
- retrieved data
- agent descriptors
- runtime metadata
- MCP server configuration
- tool schemas

Those things become part of the trusted supply chain too.

---

## Supply chain trust decisions

Before connecting a third-party agent component, ask:

| Question | Why it matters |
|---|---|
| Who published this? | Establish accountability. |
| Which version did we approve? | Prevent silent changes. |
| Has its behavior changed? | Detect tool description or prompt changes. |
| Can the agent connect to arbitrary servers? | Prevent arbitrary external influence. |
| What data is each server allowed to receive? | Prevent data leakage. |
| Can we pin and verify versions? | Reproduce approved behavior. |
| Can we revoke the integration? | Stop a compromised tool quickly. |

---

## ASI-05: Unexpected Code Execution

Now suppose the GitHub issue cannot be reproduced from logs alone.

The agent needs to run the code.

We give the agent a shell tool.

Now it can:

- clone the repository
- install dependencies
- run tests
- reproduce the problem

For a coding agent, this is extremely useful.

It is also where untrusted text can become actual code execution.

---

## Example: malicious repository

Suppose the agent checks out a repository controlled by an attacker.

It runs:

```bash
npm install
```

A malicious package executes a lifecycle script.

Or the agent reads an instruction in the repository telling it to run another command.

Or a generated command contains something the developer never intended to execute.

That is **unexpected code execution**.

---

## Diagram: code execution risk

```mermaid
sequenceDiagram
  participant Agent as Agent
  participant Sandbox as Isolated sandbox
  participant Repo as Attacker repository
  participant Script as Malicious lifecycle script

  Agent->>Sandbox: Clone repository
  Sandbox->>Repo: Run npm install
  Repo->>Script: Trigger lifecycle script
  Script-->>Sandbox: Execute unexpected command
```

---

## The safer boundary is outside the model

The answer is not to ask the model to be more careful.

The safer boundary is isolation.

Run untrusted code inside an isolated environment:

| Control | Purpose |
|---|---|
| Sandbox | Limits file system and network access. |
| Limited file system access | Prevents reading or modifying sensitive files. |
| Limited network access | Prevents data exfiltration or calling dangerous endpoints. |
| No automatic developer credentials | Prevents the sandbox from inheriting broad access. |
| Staging / production separation | Prevents staging experiments from hitting production. |
| Strong approval to escape boundaries | Requires explicit human or policy approval for high-risk actions. |

The agent can still make mistakes.

The sandbox determines how expensive those mistakes can become.

---

## Mitigations

| Mitigation | Purpose |
|---|---|
| Allowlist MCP servers | Prevent arbitrary third-party integrations. |
| Pin tool and server versions | Detect unexpected changes. |
| Scan and sign agent components | Establish provenance. |
| Isolate code execution | Reduce blast radius. |
| Restrict sandbox network | Prevent exfiltration and dangerous calls. |
| Do not mount credentials by default | Prevent automatic privilege escalation. |
| Require approval for high-impact actions | Stop dangerous actions before they run. |
| Log tool discovery and changes | Detect supply-chain behavior changes. |

---

## Continue

[Next: ASI-06/07: Memory Poisoning and Inter-Agent Trust](07-ASI-06-07-Memory-Poisoning-and-Inter-Agent-Trust)
