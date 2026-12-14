---
name: follow-up-cleanup
description: Go through overdue WhatsInfinity follow-ups one by one - log what happened, reschedule or close them. Use when the user wants to clear overdue follow-ups.
---

# Clear overdue follow-ups

1. Call `list_follow_ups` for overdue items and list them, oldest first.
2. Take them one at a time and ask what happened.
   - Spoke with the customer: `log_lead_contact` (ask how they contacted them if not said), with the next follow-up if any.
   - Not yet: `reschedule_follow_up` with an exact date and time.
   - Nothing left to do: `complete_follow_up`.
3. Never invent what was discussed. At the end, say how many are still open.
