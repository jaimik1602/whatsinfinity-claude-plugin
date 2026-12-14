---
name: daily-briefing
description: Morning summary of a WhatsInfinity workspace - chats waiting, follow-ups due and overdue, pipeline value. Use when the user asks what to do today or for a daily briefing.
---

# Daily briefing

1. Call `get_workspace_overview`.
2. If there are overdue or due follow-ups, call `list_follow_ups` for them.
3. Answer in the user's language, shortest first:
   - how many customers wait for a reply, and the inbox link;
   - follow-ups overdue and due today, oldest first, with each record's link;
   - open pipeline value by stage, and won this month.
4. Suggest at most three next actions. Change nothing unless the user asks.
