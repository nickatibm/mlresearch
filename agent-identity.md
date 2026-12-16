# AI Agent Identity: Standards, Challenges & the Road Ahead

> A focused deep-dive into how AI agents are identified, authenticated, and authorised in modern systems.

---

## What Is Agent Identity?

Agent identity refers to the **mechanisms by which an AI agent is recognised, authenticated, and authorised** as a distinct principal in a software ecosystem. As agents move beyond simple chatbots into systems that autonomously call APIs, access databases, send emails, execute code, and interact with other agents, the question of *who* (or *what*) is acting becomes critical.

Unlike a human user who logs in once and operates within a session, an agent may:
- Spin up dynamically and disappear after a task
- Spawn sub-agents (agent-to-agent delegation)
- Act on behalf of a human user (delegated identity)
- Operate across multiple services and trust boundaries
- Run unattended for extended periods

This makes identity for agents **fundamentally harder** than identity for humans or traditional software services.

---

## Why Agent Identity Matters

| Risk Without Identity | Consequence |
|---|---|
| No accountability | Cannot audit which agent took which action |
| No least-privilege enforcement | Agents operate with excessive permissions |
| Prompt injection / hijacking | Malicious content redirects agent actions under a trusted identity |
| Credential sprawl | Static API keys embedded in agent configs get leaked |
| Agent impersonation | A rogue agent claims to be a trusted one |
| Delegation abuse | An agent escalates its own privileges beyond what a user granted |

---

## The Agent Identity Stack

Agent identity can be thought of in four layers:

```
┌─────────────────────────────────────────┐
│  4. AUTHORISATION  — What can it do?    │  Scopes, policies, RBAC/ABAC
├─────────────────────────────────────────┤
│  3. DELEGATION     — On whose behalf?   │  User-to-agent, agent-to-agent
├─────────────────────────────────────────┤
│  2. AUTHENTICATION — Prove who you are  │  Tokens, certs, attestation
├─────────────────────────────────────────┤
│  1. IDENTIFICATION — Who are you?       │  Agent ID, DID, service account
└─────────────────────────────────────────┘
```

---

## Layer 1: Identification — Who Is the Agent?

An agent needs a stable, verifiable identifier. Current approaches:

### Service Accounts
The most common pattern today. Agents are provisioned like a service — given a machine identity in an IdP (e.g. Azure AD service principal, AWS IAM role, GCP service account). Simple but not purpose-built for dynamic or ephemeral agents.

### Decentralised Identifiers (DIDs)
W3C standard (`did:web`, `did:key`, `did:ion`) that allows an agent to have a **self-sovereign, cryptographically verifiable identity** not tied to a centralised IdP. Promising for multi-vendor, cross-organisation agent ecosystems but still early in adoption.

### Agent Cards (Google A2A Protocol, 2025)
In Google's Agent-to-Agent (A2A) protocol, each agent publishes an **Agent Card** — a JSON document hosted at a well-known URL (e.g. `/.well-known/agent.json`) that describes the agent's identity, capabilities, supported protocols, and authentication requirements. This is an emerging standard for agent discoverability and identity advertisement.

### Verifiable Credentials (VCs)
W3C standard allowing an agent to carry **signed, tamper-evident credentials** issued by a trusted authority (e.g. "This agent is authorised to act as a financial analyst for Acme Corp"). Pairs naturally with DIDs.

---

## Layer 2: Authentication — Proving Identity

### Short-lived Tokens (Recommended)
Issuance of **short-lived JWTs or OAuth 2.0 access tokens** scoped to specific tasks. The agent authenticates to an authorisation server, receives a time-limited token, and uses it for downstream API calls. Rotation limits blast radius if a token is compromised.

### mTLS (Mutual TLS)
Both the agent and the service it calls present certificates. Provides strong identity at the transport layer. Common in service mesh architectures (e.g. Istio, Linkerd). Well-suited for persistent, known agents in a controlled environment.

### Workload Identity Federation
Cloud-native pattern (AWS IRSA, GCP Workload Identity, Azure Federated Credentials) where an agent running in a trusted compute environment (e.g. Kubernetes pod) is **automatically issued a credential** tied to its workload identity — no static secrets required.

### API Keys (Legacy, Discouraged)
Still widely used in practice. Static, long-lived, hard to scope finely, prone to leakage. Should be replaced with short-lived tokens wherever possible.

### Hardware Attestation
Emerging for high-assurance scenarios. The agent's runtime environment (e.g. a TEE — Trusted Execution Environment) produces a **cryptographic attestation** proving the agent is running unmodified, trusted code. Relevant for regulated industries.

---

## Layer 3: Delegation — Acting on Behalf of Someone

This is one of the most complex and least-solved areas of agent identity.

### OAuth 2.0 On-Behalf-Of (OBO) Flow
Allows an agent to exchange a user's token for a new token scoped to a downstream service, preserving the user's identity through the call chain. Well-established but requires all services in the chain to support it.

### OAuth 2.0 Token Exchange (RFC 8693)
A generalised standard for token exchange, enabling **agent-to-agent delegation chains** where each hop can narrow or transform the scope of access. The correct long-term standard for agent delegation but still not universally implemented.

### SPIFFE / SPIRE
The **Secure Production Identity Framework for Everyone** (CNCF project) provides workload identity using X.509 SVIDs (SPIFFE Verifiable Identity Documents). Supports short-lived, automatically rotated identities for workloads — including agents — in cloud-native environments.

### Capability Tokens
An agent is issued a **capability token** representing a specific, bounded permission (e.g. "read this S3 bucket for the next 10 minutes") rather than a broad identity token. Aligns with the principle of least privilege and limits the damage from token compromise or prompt injection.

### Human-in-the-Loop Consent
Some frameworks (e.g. OpenAI's forthcoming agent trust model, Anthropic's model spec) require **explicit user consent** before an agent is granted delegated access to sensitive resources, with scopes approved per session or per task.

---

## Layer 4: Authorisation — What Can the Agent Do?

### Scoped Permissions
Agents should operate under **minimal scopes** — only the permissions required for the current task. This is frequently violated in practice, where agents inherit broad service account permissions.

### Policy Engines
Tools like **Open Policy Agent (OPA)** and **Cedar** (AWS) allow fine-grained, auditable authorisation policies to be defined and enforced independently of the agent's code.

### Sandboxing & Tool Restrictions
Agent frameworks (e.g. LangGraph, AutoGen) are beginning to support **tool-level authorisation** — specifying which tools an agent may invoke, under what conditions, and with what resource limits.

### Audit Logging
Every action taken under an agent's identity should be **logged with sufficient context** (agent ID, task ID, delegating user, timestamp, action taken) to support forensic investigation. This is a regulatory requirement in many sectors and an emerging baseline expectation.

---

## Current Standards Landscape (2025)

| Standard / Protocol | Body | Status | Relevance to Agent Identity |
|---|---|---|---|
| OAuth 2.0 + PKCE | IETF | Mature | Token issuance and delegation |
| RFC 8693 Token Exchange | IETF | Published | Agent-to-agent delegation |
| SPIFFE / SPIRE | CNCF | Stable | Workload identity, auto-rotation |
| W3C DID | W3C | Recommendation | Decentralised agent identifiers |
| W3C Verifiable Credentials | W3C | Recommendation | Portable agent credentials |
| OpenID Connect (OIDC) | OpenID Foundation | Mature | Identity federation for agents |
| A2A Agent Cards | Google (open) | Draft (2025) | Agent discoverability & identity advertisement |
| MCP Auth | Anthropic (open) | Active development | Auth layer for MCP tool servers |
| FIDO2 / Passkeys | FIDO Alliance | Mature (humans) | Potential for hardware-bound agent identity |

---

## Key Challenges

### 1. No Universal Agent Identity Standard
There is currently **no single accepted standard** for agent identity. Different frameworks, cloud providers and protocols use incompatible approaches. Interoperability between agents from different vendors is largely unsolved.

### 2. Ephemeral & Dynamic Agents
Traditional identity systems assume long-lived principals. Agents that spin up for seconds, complete a task, and disappear don't fit neatly into IdP provisioning workflows. **Just-in-time identity provisioning** is an emerging need.

### 3. Delegation Chain Transparency
When Agent A delegates to Agent B which calls Agent C, it is often unclear to downstream services **who ultimately authorised the action** or what the original scope was. Full chain-of-custody for delegated actions is an open problem.

### 4. Prompt Injection vs. Identity
Even a well-authenticated agent can be **hijacked via prompt injection** — malicious content in the environment instructs the agent to take actions outside its intended scope. Identity controls alone cannot prevent this; they must be combined with content filtering and sandboxing.

### 5. Credential Leakage in LLM Context
Agents frequently have credentials passed through their context window (system prompts, tool configs). These credentials are potentially visible to the LLM and to anyone with access to traces or logs. **Credential hygiene in agentic systems** is a significant unsolved challenge.

### 6. Human-Agent Identity Blurring
When an agent acts on behalf of a human, downstream systems may log the action as the human's. This creates **accountability gaps** — the human may not have intended or approved the specific action taken.

### 7. Cross-Organisational Trust
Enterprises deploying agents that interact with external APIs or partner systems have no standard way to establish **cross-domain trust** for agent identities, beyond existing federation mechanisms designed for humans.

---

## Emerging Best Practices

- ✅ **Use short-lived, scoped tokens** — never static API keys for agents
- ✅ **Provision agents as dedicated principals** — not under a human user's credentials
- ✅ **Implement least-privilege tool access** — restrict what tools/APIs each agent can call
- ✅ **Log every agent action** with full identity context (agent ID, delegating user, task ID)
- ✅ **Use workload identity federation** in cloud-native deployments
- ✅ **Require explicit user consent** for sensitive delegated operations
- ✅ **Separate agent identity from agent capability** — credentials shouldn't live in the prompt
- ✅ **Plan for agent-to-agent auth** using RFC 8693 token exchange or capability tokens
- ✅ **Treat prompt injection as an identity threat** — an identity boundary can be bypassed through content

---

## Key References & Further Reading

- RFC 8693 — OAuth 2.0 Token Exchange — [tools.ietf.org/html/rfc8693](https://tools.ietf.org/html/rfc8693)
- SPIFFE/SPIRE — [spiffe.io](https://spiffe.io)
- W3C Decentralised Identifiers (DIDs) — [w3.org/TR/did-core](https://www.w3.org/TR/did-core/)
- W3C Verifiable Credentials — [w3.org/TR/vc-data-model](https://www.w3.org/TR/vc-data-model/)
- Google A2A Protocol (Agent Cards) — [google.github.io/A2A](https://google.github.io/A2A)
- OWASP Top 10 for LLM Applications (incl. prompt injection) — [owasp.org/www-project-top-10-for-large-language-model-applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- NIST SP 800-207 Zero Trust Architecture — [csrc.nist.gov/publications/detail/sp/800-207/final](https://csrc.nist.gov/publications/detail/sp/800-207/final)
- Anthropic Model Spec (agent trust sections) — [anthropic.com/model-spec](https://www.anthropic.com/model-spec)

---

*Document prepared: June 2025 | Repository: nickatibm/mlresearch*
