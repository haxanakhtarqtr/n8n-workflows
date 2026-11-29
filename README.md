# n8n Workflows — Production Patterns

Battle-tested n8n workflow templates, exported from live production instances.

## 24/7 Agentic Support Agent

A customer-support agent that answers inquiries around the clock, judges priority, logs every ticket to Google Sheets, and escalates to a human only when needed.

```
Webhook (POST /support-agent)
   ├─► NIM Embed Query (HTTP → NVIDIA NIM embeddings API, 2048-dim)
   ├─► Read RAG_Catalog (Google Sheets read — vector rows)
   ├─► RAG Retrieve (Code — cosine similarity, top-3 catalog matches)
   │
   └─► AI Agent (n8n agent node, LLM of your choice + per-customer memory)
        │  ← retrieved catalog context injected into the prompt
        ▼
   Parse Decision (Code)
   regex-parses the agent's structured decision block:
   PRIORITY: HIGH | MEDIUM | LOW   ·   ESCALATE: YES | NO
        │
        ▼
   Shape Ticket Row (Code) → Log Ticket (Google Sheets append)
        │
        ▼
   Needs Escalation? (IF)
   ├─ yes → Send Escalation (Gmail) → your escalation inbox
   └─ (no)  → Build Response
              ↑
              └── merges here → JSON response to the caller
```

**Design note:** the LLM is asked to finish its reply with a machine-parseable
`PRIORITY/ESCALATE` block. Deterministic post-processing nodes (Code → Sheets →
IF → Gmail) execute on that decision. This "structured decision protocol"
pattern works reliably even on LLM endpoints that don't support tool-calling,
and keeps side-effects observable and testable.

**Guarantees encoded in the system prompt:**
- reply < 150 words, in the customer's language
- priority judged HIGH / MEDIUM / LOW (quote/order/urgent = HIGH)
- escalation **only** on explicit human request or complex complaint
- no invented prices or stock — "we will confirm and follow up"
- every ticket logged; human follow-up commitment line at the end

### RAG: Retrieval-Augmented Product Answers

The agent does not guess prices or stock — it retrieves them. Before the LLM
runs, the customer message is embedded (NVIDIA NIM embeddings API) and matched
against a `RAG_Catalog` sheet tab (cosine similarity, top-3). The retrieved
context is injected into the agent's prompt, and a system-prompt rule enforces
that product facts come **only** from that context.

```
Webhook ─► NIM Embed Query ─► Read RAG_Catalog ─► RAG Retrieve ─► AI Agent
```

- **Ingestion** is a separate workflow: `24-7-support-agent/rag-ingest-feni-catalog.json`
  (active webhook `POST /webhook/rag-ingest`). It embeds the product rows and
  appends them — with their 2048-dim vectors — to the `RAG_Catalog` tab.
  Clear the tab before re-running so rows don't duplicate.
- **Graceful degradation:** `NIM Embed Query` and `Read RAG_Catalog` both run
  with `onError: continue`. If the embedding call or the sheet read fails, the
  agent still answers — it just falls back to "I'll confirm with our team".
- **Why HTTP instead of an embedding node?** Many n8n instances (including the
  one this was built on) don't have the built-in embedding / vector-store node
  types enabled. An HTTP Request node with a static `Authorization` header is
  portable everywhere; the NIM key lives in the JSON, so use the
  `REPLACE_WITH_YOUR_NIM_API_KEY` placeholder when publishing.

### Setup
1. Import `24-7-support-agent/24-7-support-agent.json` **and**
   `24-7-support-agent/rag-ingest-feni-catalog.json` into n8n
2. Map your credentials: LLM (OpenAI-compatible), Google Sheets (OAuth),
   Gmail (OAuth), and set your NVIDIA NIM key on the two embedding nodes
3. Replace the placeholders:
   - `REPLACE_WITH_YOUR_SHEET_ID` — a Google Sheet with a header row: `timestamp | name | email | message | priority`
   - `REPLACE_WITH_YOUR_NIM_API_KEY` — on `NIM Embed Query` (agent) and `NIM Embed Catalog` (ingest)
   - `your-escalation-inbox@yourcompany.com` — where escalations land
4. **Enable the Google Sheets API** in the GCP project behind your OAuth credential — without this, every Sheets call fails with `403 SERVICE_DISABLED`
5. Activate the **ingest** workflow first, then hit `POST /webhook/rag-ingest`
   to create the `RAG_Catalog` tab and load the vectors
6. Activate the agent workflow

### Test
```bash
curl -X POST https://YOUR_N8N_DOMAIN/webhook/support-agent \
  -H "Content-Type: application/json" \
  -d @24-7-support-agent/test-payload.json
```

Expected:
```json
{
  "reply": "...",
  "priority": "HIGH",
  "escalated": false,
  "ticketLogged": true,
  "status": "ok"
}
```

For the escalation path, use `test-payload-escalation.json` — the agent sets
`escalated: true`, a Gmail escalation lands in your inbox, and the ticket is
still logged to the sheet.

To verify the RAG path, ask about a product that exists in your `RAG_Catalog`
tab — the reply should quote the retrieved price/stock. Then ask about a
product that isn't in the catalog; a well-guardrailed agent says it will
confirm with the team instead of inventing a price.

### Gotchas (learned in production)
| Symptom | Cause |
|---|---|
| Every Google Sheets call → `403 Forbidden` | Google Sheets API not enabled in the GCP project behind the OAuth credential (error body points to the enable link) |
| IF node never routes to the true branch | n8n IF v2 reads the left side from `leftValue`, not the legacy `value` field |
| Agent refuses / 400 errors when using AI tool nodes | LLM endpoint doesn't accept the `tools` parameter — use the structured decision block pattern instead |
| Sheets append fails with column-mapping errors | Tab name in the node must match the actual tab; add a header row first when using autoMap |
| Embedding node shows "Unrecognized node type" | The built-in embedding / vector-store node types aren't enabled on this instance — use the HTTP Request + NIM pattern in this repo instead |
| NIM embeddings return `410 Gone` | The requested embed model is EOL — use a current NIM embedding model (e.g. `nvidia/nemotron-3.5-embed-1b`) |
| Agent still invents prices after RAG added | The context isn't actually reaching the prompt, or the system-prompt rule that confines facts to retrieved context is missing — check the `Read RAG_Catalog` row and the agent's system message |
