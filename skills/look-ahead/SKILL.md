---
name: look-ahead
description: List every compliance deadline across a DueDraft CA or CS firm's clients in the next 15 days, earliest first. Use when the user asks what is coming up, what is due in the next two weeks, or to plan the next fortnight in DueDraft.
---

# Look ahead 15 days

1. Call `get_upcoming_deadlines` with `dueWithinDays` set to 15.
2. List every deadline earliest first: due date (DD/MM/YYYY), client, filing, the person responsible if the tool gives one, and the risk level.
3. Group by week if the list is long. Give every line its DueDraft link.
4. If nothing is due in the next 15 days, say so plainly.
