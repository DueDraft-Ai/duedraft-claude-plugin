# DueDraft for Claude

Client due dates and drafts, from your DueDraft firm.

DueDraft is a practice platform for Indian CA and CS firms. Connect your DueDraft account and ask what is due this week, which clients have overdue GST or ROC filings, what needs attention, what changed since your last visit, or find a client, matter or draft.

The connection is read-only: it sees only what your role in DueDraft already allows, and it cannot change, file or send anything.

## What is inside

- The DueDraft connector (MCP, `https://api.duedraft.ai/mcp`). You sign in with your DueDraft account the first time you use it.
- A `firm-status` skill that helps Claude pick the right DueDraft tool and answer in the format CA firms use.
- Five ready workflows: `morning-brief` (due, overdue, waiting and what changed), `client-status` (where one client stands), `look-ahead` (every deadline in the next 15 days), `what-changed` (new since your last visit) and `team-week` (who is behind and who has room; for the Owner, Firm Admins and Managers).
- Setup steps: https://duedraft.ai/help/claude-chatgpt/

## What data is sent and kept

- The plugin talks to one server only: DueDraft's own API at `https://api.duedraft.ai/mcp`. Nothing is sent anywhere else.
- When Claude calls a DueDraft tool, it sends that tool's request (for example a search phrase or a client id) with your DueDraft sign-in. DueDraft answers with data your role can already see in DueDraft: client names, filings and due dates, matters, drafts and team tasks.
- Everything is read-only. The plugin cannot create, change, file, send or delete anything.
- DueDraft keeps a short audit line for each tool call: which tool, which user and when. It does not keep your question, Claude's answer or the tool's arguments.
- Sign-in uses OAuth with your DueDraft account. You can disconnect at any time in DueDraft under Firm settings > Claude and ChatGPT.
- Privacy policy: https://duedraft.ai/privacy/

## Try asking

- "What's due this week for my firm?"
- "Which clients have overdue filings?"
- "What changed since I last looked?"

## Links

- Website: https://duedraft.ai
- Privacy: https://duedraft.ai/privacy/
- Terms: https://duedraft.ai/terms/
- Contact: contact@duedraft.ai

Publisher: Lawquest AI Tech Private Limited
