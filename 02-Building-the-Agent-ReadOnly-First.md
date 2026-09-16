# 02: Building the Agent — Read-Only First

Let us build a small agent.

We are imagining an **engineering support agent**.

It can:

- read GitHub issues from one repository
- search internal engineering documentation
- produce a summary

Example prompt:

> Find the open payment issues from this week.  
> Understand what customers are reporting.  
> Give me a summary.

At this point, the agent is mostly reading.

It cannot:

- change code
- deploy anything
- delete anything
- call production APIs
- post comments
- run shell commands

This is important.

You do not need a complicated agent security architecture just because you added an LLM.

If your model receives text and produces text, your existing application security controls may already cover a large part of the risk.

The interesting problem starts when you give the model **authority to act**.

---

## Simple read-only architecture

```mermaid
flowchart TD
  U["User asks for payment issue summary"] --> A["Agent"]
  A --> G["GitHub issues<br/>read-only"]
  A --> D["Internal docs<br/>search"]
  A --> O["Summary output"]
```

---

## Read-only does not mean safe

Even a read-only agent has a problem.

The GitHub issue itself is **untrusted input**.

An issue may contain:

- customer complaints
- logs
- stack traces
- environment details
- hidden instructions

The model receives both:

1. your instruction
2. the issue text

as language.

Depending on how the application is built, the model may treat malicious text inside the issue as another instruction.

That is the beginning of **agent goal hijack**.

---

## Key point

A simpler architecture is still useful.

The agent may make a bad decision, but the system has not yet given it enough authority to turn that decision into a serious action.

The security value is in limiting blast radius.

- read-only agent: can read and summarize
- tool-enabled agent: can comment, create issues, query databases
- credential-enabled agent: can act as a user or service
- code-executing agent: can run commands
- memory-enabled agent: can influence future sessions
- multi-agent system: can spread errors and influence other agents

Each step increases capability.

Each step increases risk.

---

## Continue

[Next: ASI-01: Agent Goal Hijack](03-ASI-01-Agent-Goal-Hijack)
