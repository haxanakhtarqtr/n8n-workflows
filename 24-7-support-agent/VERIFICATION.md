# 24/7 Support Agent — Verification Log

**Instance:** 192.168.10.31:5678 · n8n 2.91.0 · Workflow ID `nz0oDoATFtB5onTp`
**RAG Ingest workflow:** `XJ32nBI8GJT12TYa` (active, `POST /webhook/rag-ingest`)
**Verified:** 27–28 Nov 2026 · All tests run against the LIVE published workflow

## Test 1 — Quote Inquiry (ticket log, no escalation)

**Request** (`test-payload.json`):
```json
{
  "name": "Ahmed",
  "email": "ahmed@example.com",
  "message": "Assalamu alaikum, I need a price quote for 200 units of trading goods for our retail branch in Doha. Can you confirm delivery times? We want to place the order this week."
}
```

**Response (200 OK):**
```json
{
  "reply": "Wa alaikum assalam, Ahmed! ... I'd be happy to help with your quote for 200 units ... standard Doha delivery is typically 3–5 business days ... A team member will follow up within one business day.",
  "priority": "HIGH",
  "escalated": false,
  "ticketLogged": true,
  "status": "ok"
}
```

**Sheet row written** (Google Sheet, tab Sheet1):
```
2026-11-27T20:49:42Z | Ahmed | ahmed@example.com | Assalamu alaikum, I need a price quote for 200 units... | HIGH
```

## Test 2 — Complaint + Human Request (escalation path)

**Request** (`test-payload-escalation.json`):
```json
{
  "name": "Sara",
  "email": "sara@example.com",
  "message": "I want to speak to a human representative please. My last order was delivered 3 days late and the customer service is unacceptable. I am very unhappy and I want to raise a formal complaint with a real person."
}
```

**Response (200 OK, execution 81):**
```json
{
  "reply": "Dear Sara, I'm truly sorry that your last order arrived three days late. ... I've marked your request for immediate escalation ... Thank you for giving us the chance to make this right, Sara. A team member will follow up within one business day.",
  "priority": "HIGH",
  "escalated": true,
  "ticketLogged": true,
  "status": "ok"
}
```

**Escalation email sent via Gmail** (message id `1a21ec94995218c2`) to the escalation inbox:
- Subject: `Escalated inquiry | priority HIGH | from Sara`
- Body: customer name/email/priority + full original message + the AI reply that was sent

**Sheet row written:**
```
2026-11-27T20:52:00Z | Sara | sara@example.com | I want to speak to a human representative please... | HIGH
```

## RAG Phase 2 — Retrieval-Augmented Answers (verified 28 Nov 2026)

Pipeline: `Webhook → NIM Embed Query (nemotron-3.5-embed-1b, 2048-dim) → Read RAG_Catalog (Sheets) → RAG Retrieve (cosine top-3, Code) → AI Agent (context in prompt)`.
Ingestion: `POST /webhook/rag-ingest` → 10 sample catalog rows with 2048-dim embeddings in the `RAG_Catalog` tab (read-back: `rowCount: 10`, embedding ≈ 25.8K chars).

### RAG Test 1 — Known product (retrieved price, not a guess)
**Request:** "What is the price of Feni Grey Cement 50kg? How much is it in QAR?"

**Response (200 OK):** agent replies with the retrieved catalog price
(`QAR 38` for this dataset — the base LLM does not know it), the minimum-order
note, and in-stock status.
**Why it passes:** price / min-order / delivery note all come from the
retrieved `RAG_Catalog` row — the base LLM did not know this price.

### RAG Test 2 — Unknown product (honesty guardrail holds)
**Request:** "Do you have blue marble countertops for kitchen? What would the price be?"

**Response (200 OK):** agent says it does **not** have confirmed pricing/stock
for that item, promises to confirm with the team.
**No invented price** — top-3 retrieved matches were unrelated → context
insufficient, guardrail held.

### RAG Test 3 — Escalation still works with RAG in the chain
**Request:** "I need to speak with a human sales representative about a large steel rebar order."

**Response (200 OK):** `escalated: true` (Gmail sent to the escalation inbox),
ticket logged, and the reply additionally cites retrieved rebar facts
(price per ton + availability from the catalog).

## Behaviour checks
- [x] Reply kept under 150 words, customer's language (Urdu greeting in reply to Urdu message)
- [x] No invented prices/stock — agent offered to confirm and follow up
- [x] Product prices/stock answered from retrieved RAG context when available (RAG Test 1)
- [x] RAG retrieval is graceful-degradation: NIM/Read nodes run with `onError: continue`, agent falls back to "will confirm" if no context
- [x] Machine decision block (`PRIORITY/ESCALATE`) stripped from customer reply
- [x] Escalation fires ONLY on human request / complaint (Test 1: no email)
- [x] Every inquiry logged to the ticket sheet
- [x] Customer reply always ends with the follow-up commitment line

## Known gotchas (documented in SETUP-README.md / repo README)
1. Google Sheets API must be enabled in the GCP project behind the OAuth credential, else every call 403s (`SERVICE_DISABLED`)
2. n8n IF v2 reads the left side of a condition from `leftValue`, not the legacy `value` field
3. LLM endpoint without tool-calling support → use a structured decision block in the agent output + deterministic post-processing nodes instead of AI tool nodes
4. Google Sheets tab name must match the node `sheetName` parameter; add a header row first for autoMap
5. googleSheets **create-sheet** operation takes the tab name in parameter **`title`** (not `sheetName`) — a wrong param silently uses the default `n8n-sheet` tab
6. googleSheets **read** operation is resource `sheet` / operation `read` (there is no `table` resource in v4.7)
7. Respond To Webhook node ignores `responseBody` unless `respondWith` is set (default = `firstIncomingItem`)
8. NVIDIA NIM: old embed models are EOL (410); `nemotron-3.5-embed-1b` is asymmetric — `input_type` is mandatory ("passage" vs "query")
9. This n8n instance: all langchain embedding node types + LanceDB/Chroma are "Unrecognized node type" — embeddings must come via an HTTP Request node
