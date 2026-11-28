# n8n Workflows — Production Patterns

Battle-tested n8n workflow templates, exported from live production instances.

## 24/7 Agentic Support Agent

A customer-support agent that answers inquiries around the clock, judges priority, logs every ticket to Google Sheets, and escalates to a human only when needed.

```
Webhook (POST /support-agent)
   └─► AI Agent (n8n agent node, LLM of your choice + per-customer memory)
        │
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

### Setup
1. Import `24-7-support-agent/24-7-support-agent.json` into n8n
2. Map your three credentials: LLM (OpenAI-compatible), Google Sheets (OAuth), Gmail (OAuth)
3. Replace the placeholders:
   - `REPLACE_WITH_YOUR_SHEET_ID` — a Google Sheet with a header row: `timestamp | name | email | message | priority`
   - `your-escalation-inbox@yourcompany.com` — where escalations land
4. **Enable the Google Sheets API** in the GCP project behind your OAuth credential — without this, every Sheets call fails with `403 SERVICE_DISABLED`
5. Publish/activate the workflow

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

### Gotchas (learned in production)
| Symptom | Cause |
|---|---|
| Every Google Sheets call → `403 Forbidden` | Google Sheets API not enabled in the GCP project behind the OAuth credential (error body points to the enable link) |
| IF node never routes to the true branch | n8n IF v2 reads the left side from `leftValue`, not the legacy `value` field |
| Agent refuses / 400 errors when using AI tool nodes | LLM endpoint doesn't accept the `tools` parameter — use the structured decision block pattern instead |
| Sheets append fails with column-mapping errors | Tab name in the node must match the actual tab; add a header row first when using autoMap |
