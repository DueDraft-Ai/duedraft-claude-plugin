---
name: team-week
description: Give the Owner, Firm Admins or Managers of a DueDraft firm an overview of the team's work this week - who has the most overdue filings, who has room, and the top overdue filings. Use when the user asks about the team, workload, who is behind, or who is free in DueDraft.
---

# Team this week

1. Call `get_team_board`. It counts, for each person and each client, the filings that are overdue, due soon and done in the current month, and lists the top overdue and due-soon filings.
2. Lay the answer out under these headings:
   - Who has the most overdue (name and counts, most first)
   - Who is free (the people with the fewest open filings, as far as the board shows them)
   - Top overdue filings (client, filing, due date DD/MM/YYYY, owner and DueDraft link)
3. Point out which due-soon filings fall in the next 7 days.
4. If the tool says "The team board is not switched on for this firm." or "Your role in this firm cannot see the team board.", tell the user exactly that sentence and stop.
5. For what one person is working on, call `get_team_board` again with `person` set to their name.
