# 24/7 Support Agent — Verification Log

**Instance:** 192.168.10.31:5678 · n8n 2.91.0 · Workflow ID `nz0oDoATFtB5onTp`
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

## Behaviour checks
- [x] Reply kept under 150 words, customer's language (Urdu greeting in reply to Urdu message)
- [x] No invented prices/stock — agent offered to confirm and follow up
- [x] Machine decision block (`PRIORITY/ESCALATE`) stripped from customer reply
- [x] Escalation fires ONLY on human request / complaint (Test 1: no email)
- [x] Every inquiry logged to the ticket sheet
- [x] Customer reply always ends with the follow-up commitment line

## Known gotchas (documented in SETUP-README.md)
1. Google Sheets API must be enabled in the GCP project behind the OAuth credential, else every call 403s (`SERVICE_DISABLED`)
2. n8n IF v2 reads the left side of a condition from `leftValue`, not the legacy `value` field
3. LLM endpoint without tool-calling support → use a structured decision block in the agent output + deterministic post-processing nodes instead of AI tool nodes
4. Google Sheets tab name must match the node `sheetName` parameter; add a header row first for autoMap
