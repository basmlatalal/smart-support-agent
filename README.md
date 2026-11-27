# Smart E-Commerce Support Agent (n8n)

A team-ready AI support system built in n8n: it **routes** each customer message to a specialist agent, reads **real data** from Google Sheets, **remembers** the chat, tracks **ticket state**, and **escalates to a human** when needed.

```
Chat Trigger -> Load Ticket -> Prepare Context -> Upsert Ticket -> Router
   Router -> Orders Agent  (tool: Lookup Order)  \
          -> Refunds Agent (tool: Refund Check)   -> Parse Reply -> Save State -> Reply
          -> General Agent (store FAQ only)      /
          -> Escalate to Human (Other / agent failed twice) -> Parse Reply
```

## Files
| File | Purpose |
|---|---|
| `Smart_Support_Agent.workflow.json` | The n8n workflow (import it) |
| `Smart_Support_DB.xlsx` | Database with `Orders` and `Tickets` tabs |
| `PATTERN_CARD.md` | Design description |
| `TEST_RESULTS.md` | Test table + screenshots |
| `GOOGLE_SHEET_LINK.md` | Link to the Google Sheet with real tickets |

## Setup
1. Upload `Smart_Support_DB.xlsx` to Google Drive and open it as a Google Sheet (tabs `Orders`, `Tickets`). The `Tickets` tab must contain the placeholder row `SETUP-ROW` (already included in the xlsx) - do not delete it.
2. In n8n: **Workflows -> Import from file** -> choose `Smart_Support_Agent.workflow.json`.
3. In every Google Sheets node (Load Ticket, Upsert Ticket, Lookup Order, Refund Check, Save State) paste your Sheet ID and select your Google credential.
4. Select your Google Gemini (PaLM) API credential on the 4 chat model nodes.
5. Open the chat panel and run the 5 tests.

## Phases mapping
1. Prototype - Chat Trigger + one agent (screenshot it before building the rest)
2. Router - Text Classifier with Orders / Refunds / General / Other
3. Tools - Google Sheets tools using `$fromAI('order_id')`
4. Memory + State - Simple Memory (sessionId, window 4) + `Tickets` sheet
5. Context + Errors - STATUS/SUMMARY format, summary reused, Retry On Fail (2) + error output -> Escalate

## Phase 1 result (the "before" version)
One chat + one agent with no data. Asked "Where is my order ORD-1001?" the agent had no data, so it said it could not access order information and gave generic tracking advice (`screenshots/phase1.png`).

## Results
See `TEST_RESULTS.md` for the test table and `PATTERN_CARD.md` for the design description.

## Security note
No API keys are stored in this repository. Add your own Google Gemini and Google Sheets credentials in n8n after importing the workflow.
