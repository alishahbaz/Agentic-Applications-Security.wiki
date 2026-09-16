# 05: Descope Agent Identity Hub — Identity Plumbing for Agents

This section is based on the sponsor segment, but it is useful because it shows a practical pattern for agent identity.

The OAS Top 10 repeatedly recommends the same controls:

- least privilege
- short-lived tokens
- separate agent identities
- fast revocation
- audit trails

But building this properly means handling:

- OAuth / PKCE
- client registration
- user consent
- token exchange
- secure credential storage
- scope enforcement
- downstream token management

That is a substantial amount of identity plumbing before you can even touch your agent.

Descope’s Agentic Identity Hub is an identity and authorization layer built for agents and MCP servers.

The flow is worth understanding.

---

## Follow the token

When an MCP client, such as Claude or Cursor, wants to use your MCP server, it can discover the identity provider through your server’s well-known metadata endpoint and register as an OAuth client.

The user logs in and sees a consent screen listing exactly which tools the agent is requesting.

The identity provider then issues a short-lived JWT scoped to your server as the audience.

The scopes can be fine-grained:

- `calendar:read`
- `calendar:write`

Policies decide which scopes this agent, user, and tenant can request.

Your MCP server validates the token, enforces the scopes, and runs the tool.

If the tool needs to call a downstream system, such as Google or Slack, the server performs a token exchange.

A vault holds the third-party credential, handles refresh, and returns a working token at runtime.

The agent never sees the long-lived secret.

Every step is logged:

- registration
- consent
- issuance
- exchange
- tool use

That gives you:

- instant revocation
- audit trail
- scoped access
- separation between agent and long-lived secrets

---

## Diagram: agent identity flow

```mermaid
sequenceDiagram
  participant Client as MCP client
  participant ID as Identity provider
  participant User as User
  participant Server as MCP server
  participant Downstream as Downstream API

  Client->>ID: Discover and register OAuth client
  ID->>User: Show consent screen
  User-->>ID: Approve requested scopes
  ID->>Server: Issue short-lived scoped JWT
  Server->>Server: Validate token and enforce scopes
  Server->>Downstream: Exchange token for downstream access
  Downstream-->>Server: Return working access token
```

---

## Why this matters for agents

The agent does not get a permanent broad credential.

Instead, the system mediates trust:

| Step | Security value |
|---|---|
| OAuth client registration | The client is known. |
| User consent | The human approves the specific requested scopes. |
| Short-lived JWT | Credential lifetime is limited. |
| Fine-grained scopes | Read and write are separate permissions. |
| Server-side validation | The MCP server enforces permissions. |
| Token exchange | Downstream credentials stay out of the agent. |
| Vault storage | Long-lived secrets are not exposed to the model. |
| Audit logging | You can trace which user authorized which action. |

---

## Important limitation

Identity alone does not solve everything.

It cannot protect the agent from:

- poisoned memory
- unsafe code
- malicious third-party tools
- prompt injection
- supply-chain changes
- rogue behavior

Identity is a control.

It is not the whole architecture.

---

## Continue

[Next: ASI-04/05: Supply Chain and Code Execution](06-ASI-04-05-Supply-Chain-and-Code-Execution)
