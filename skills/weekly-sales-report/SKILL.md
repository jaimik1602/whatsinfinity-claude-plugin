---
name: weekly-sales-report
description: Weekly or monthly sales and WhatsApp report from WhatsInfinity - leads by source, win rate, delivery numbers and team results. Use when the user asks for a report, review or summary of a period.
---

# Sales report

1. Work out the period from the request (default: the last 7 days).
2. Call `get_sales_report`, `get_messaging_report` and `get_team_report` with that period.
3. Report, with numbers from the tools only:
   - new, won and lost leads; win rate by source;
   - messages sent, delivered, read and failed, compared with the period before, and the main failure reason;
   - each team member's won leads and overdue follow-ups;
   - two or three things worth acting on, each tied to a number above.
4. Say when a figure is missing (for example leads without an amount) and do not estimate it.
