# Privaro × AI Agents

How to run autonomous AI agents (LangChain, CrewAI, OpenAI Agents, custom
frameworks) without exposing real personal data to the LLM at any step of
a multi-step, multi-tool agent run.

This guide covers the **Agent API** specifically — a separate, purpose-built
set of endpoints from Privaro's single-turn `/v1/proxy/protect`, designed
for the shape agent workloads actually have: several steps, several tool
calls, one logical "run" that needs to be revealed and audited as a unit
at the end, not per-message.

---

## Why agents need a different API than single-turn chat

A single chat turn (`/v1/proxy/protect` + `/v1/proxy/detokenize`) is scoped
by `conversation_id` — you generate one UUID, reuse it for that one
protect/detokenize pair, done.

An agent run is different in three ways that matter:

1. **Many steps, one logical unit.** An agent might call the LLM 5+ times
   (initial reasoning, tool call, tool result, follow-up reasoning, final
   answer) before producing output a human should see. You don't want to
   track a separate `conversation_id` by hand across every one of those
   calls.
2. **Tool outputs are untrusted input too.** A CRM lookup, a database
   query, a web search result — anything a tool returns can contain real
   PII just as easily as the user's own message, and needs to go through
   the same protection before the LLM sees it.
3. **You need one clean "reveal everything" step at the end**, and one
   audit record for the whole run — not one per message.

The Agent API models this directly: you open a **run**, `protect()` as many
steps as the agent takes (user messages and tool outputs alike), then
`reveal()` the final output once, and `end()` the run.

---

## Architecture

```
start_agent_run()
      │
      ▼
┌─────────────────────────────────────────┐
│  Repeat for each step the agent takes:   │
│                                           │
│  protect(agent_run_id, messages)         │
│        │                                 │
│        ▼                                 │
│  Call your LLM with the sanitized text   │
│        │                                 │
│        ▼                                 │
│  (tool call happens, if any)             │
│        │                                 │
│        ▼                                 │
│  protect(agent_run_id, [tool output])    │
└─────────────────────────────────────────┘
      │
      ▼
reveal(agent_run_id, final_llm_output)  ──▶  real values restored
      │
      ▼
end_agent_run(agent_run_id)  ──▶  run closed, audit finalized
```

---

## The four endpoints

All authenticate with your Privaro API key (`X-Privaro-Key` header) — an
organization-level key, not tied to a human user or session.

Base URL: `https://api.privaro.ai/v1/agent`

### 1. Start a run

```
POST /v1/agent/run/start
```

| Field | Required | Notes |
|---|---|---|
| `pipeline_id` | ✅ | From Privaro → Pipelines |
| `agent_name` | ❌ | Free text, shown in audit logs |
| `agent_framework` | ❌ | e.g. `"langchain"`, `"crewai"`, `"openai-agents"` |
| `external_run_id` | ❌ | Your own tracking id, if you have one |
| `metadata` | ❌ | Any JSON object — echoed into audit logs |

Response includes `agent_run_id` — save it, every other call needs it.

### 2. Protect a step

```
POST /v1/agent/protect
```

| Field | Required | Notes |
|---|---|---|
| `agent_run_id` | ✅ | From step 1 |
| `messages` | ✅ | Array of `{ role, content }`, 1-50 items — same shape whether it's a user message or a tool's output |
| `step_index` | ❌ | Track ordering explicitly if you want it in audit logs |
| `mode` | ❌ | `tokenise` (default) \| `anonymise` \| `block` |
| `optimize_context` | ❌ | Default `false` — compress tokenised messages to save LLM context (same flag as `/v1/proxy/protect`) |

Call this once per step — once for the user's initial message, again for
each tool's output, etc.

### 3. Reveal the final output

```
POST /v1/agent/reveal
```

| Field | Required | Notes |
|---|---|---|
| `agent_run_id` | ✅ | |
| `text` | ✅ | The LLM's final output text, containing `[TYPE-0001]`-style tokens to reverse |

**Field name note:** this is `text`, not `content` — a real, if easy,
mistake to make since `protect`'s messages use `content`. Sending `content`
here triggers a 422 (the field is required, no default).

### 4. End the run

```
POST /v1/agent/run/end
```

| Field | Required | Notes |
|---|---|---|
| `agent_run_id` | ✅ | |
| `status` | ❌ | `completed` (default) \| `failed` \| `cancelled` |

Closes the run and finalizes its audit trail. Call this even if the agent
failed partway through — use `status: "failed"` so it's reflected
accurately, rather than leaving the run open indefinitely.

---

## What NOT to send here

- **No `conversation_id` field on any of these.** Agent runs are scoped by
  `agent_run_id` instead — sending a `conversation_id` anyway won't error
  (unknown fields are silently dropped), it just does nothing.
- **Real API keys or secrets don't belong in agent messages.** If a tool
  needs credentials, keep those in your own agent framework's config —
  Privaro protects *personal data flowing through the conversation*, not a
  general secrets manager.

---

## Full working example

A complete, runnable script — start run → protect user message → call
OpenAI → protect a fake CRM tool output → call OpenAI again → reveal →
end run — lives in a separate repo, kept in sync with the real API:

👉 **[privaro-openai-agents-example](https://github.com/Maperez1972/privaro-openai-agents-example)**

Framework-specific integration examples:

- [LangChain](https://github.com/Maperez1972/privaro-langchain-example) — single-turn `/v1/proxy/protect` flow, not yet ported to the Agent API above
- [CrewAI](https://github.com/Maperez1972/privaro-crewai-example) — same
- [n8n](https://github.com/Maperez1972/privaro-n8n-example) — workflow-based, HTTP Request nodes

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `422` on `/v1/agent/reveal` | Sent `content` instead of `text` | The field is named `text` — see note above |
| `404 agent_run_not_found` | `agent_run_id` doesn't exist, expired, or belongs to a different org | Re-check the value returned by `/v1/agent/run/start` — it's not the same thing as `pipeline_id` |
| A step's tokens don't reverse correctly in `reveal` | The step's `protect()` call used a different `agent_run_id` than the one passed to `reveal()` | All calls for one logical run must share the exact same `agent_run_id` from start to end |

---

## Verified against

Every endpoint, field name, and requirement in this guide was checked
directly against the real proxy source, not assumed from convention:
`app/routers/agent.py` in [privaro-proxy](https://github.com/Maperez1972/privaro-proxy)
(`AgentRunStartRequest`, `AgentProtectRequest`, `AgentRevealRequest`,
`AgentRunEndRequest`, `AgentMessage`).

If Privaro's Agent API changes, this guide can drift — please open an
issue if something here stops matching reality.
