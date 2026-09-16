# 04: ASI-02 and ASI-03 — Tool Misuse and Credential Abuse

Now the support team likes the agent.

So we add tools.

The agent can now:

- post comments on GitHub
- create issues for another team
- query a staging support database

This makes the agent much more useful.

But the malicious GitHub issue becomes more dangerous.

The attacker no longer needs to:

- break into GitHub
- steal a token
- compromise the model
- inject code directly

The attacker only needs to convince the agent to use one of its legitimate tools in the wrong way.

---

## ASI-02: Tool Misuse

ASI-02 is about the agent using a valid tool in an unauthorized or unintended way.

The tool itself may be working exactly as designed.

The authorization check may even succeed.

The problem is that the action does not match what the user or workflow actually intended.

Examples:

| Tool | Legitimate use | Misuse |
|---|---|---|
| `get_customer_record` | Fetch customer context for the current issue | Expose unrelated customer data |
| `post_github_comment` | Add a triage summary | Leak secrets into a public issue |
| `create_issue` | Escalate to another team | Spam or manipulate other teams |
| `query_support_db` | Check payment failures | Pull PII or internal data outside the task |

The security boundary cannot simply be:

> “The model decided to call the tool.”

The model’s decision is only a request.

Something outside the model must decide whether the action is allowed.

---

## Tool authorization diagram

```mermaid
flowchart TD
  A["Agent decides tool call"] --> P["Outside policy check"]
  P -->|matches task + user + agent + scope| T["Tool executes"]
  P -->|does not match| D["Deny and log"]
```

---

## ASI-03: Identity and Privilege Abuse

The agent needs credentials to call APIs.

The easiest implementation is obvious:

- give it a GitHub token
- reuse a developer token
- put a service account token in an environment variable
- reuse an OAuth delegated token

Initially, this works.

This is how many normal applications call APIs.

But an autonomous agent creates a new question:

> When GitHub receives this request, who is actually acting?

Possible answers:

- the human user
- the agent
- the application
- the current task
- the agent on behalf of the user for one task

Those are not always the same thing.

---

## Why broad credentials are dangerous

Suppose a user has permission to merge pull requests.

That does not automatically mean every agent they run should receive permanent permission to merge pull requests.

Even if a user authorizes an agent to merge one dependency update, that does not mean the agent should keep that permission tomorrow when triaging an unrelated security issue.

The problem becomes worse when downstream systems only see a broad identity.

They may know the credential is valid.

But they may not know:

- which agent is acting
- which user delegated the authority
- what task is running
- which tools the task needs
- how long the authority should exist
- whether the authority can be revoked independently

---

## Agent identity questions

A useful agent identity system should support these questions:

| Question | Why it matters |
|---|---|
| Which agent is this? | Prevents one agent from inheriting another agent’s trust. |
| Which user is it acting for? | Preserves human accountability. |
| What task is it performing? | Limits access to the current task. |
| Which tools can it use? | Prevents unrelated tool calls. |
| Which data can it access? | Prevents data leakage. |
| How long should access exist? | Reduces long-lived credential risk. |
| Can we revoke it independently? | Allows stopping the agent without disabling the human. |

---

## Better pattern: short-lived, narrowly scoped access

Instead of giving the triage agent a permanent broad GitHub token:

```text
agent has permanent broad GitHub token
```

give the task scoped access:

```text
task receives temporary permission to read issues and create comments only
```

Example:

| Capability | Allowed for this task? |
|---|---|
| Read issues | yes |
| Create comment | yes |
| Merge code | no |
| Modify repository settings | no |
| Query production database | no |
| Access secrets | no |

The credential expires when the task finishes.

---

## Mitigations

| Mitigation | Purpose |
|---|---|
| Task-scoped permissions | Limit access to what the current task needs. |
| Short-lived tokens | Reduce the value of stolen or cached credentials. |
| Separate agent identity | Distinguish agent actions from human actions. |
| Policy checks outside the model | Prevent the model from being the final authorization boundary. |
| Least privilege | Reduce blast radius. |
| Audit tool calls | Detect misuse and understand incidents. |
| Independent revocation | Stop the agent without disabling the human user. |

---

## Continue

[Next: Descope Agent Identity Hub](05-Descope-Agent-Identity-Hub)
