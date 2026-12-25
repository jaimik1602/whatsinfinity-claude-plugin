---
name: create-template
description: Write a WhatsApp message template in WhatsInfinity, check it against Meta's rules, then save it as a draft or submit it to Meta for approval. Use when the user wants a new template, an approval-ready message, or to fix a rejected template.
---

# Create a WhatsApp template

1. Ask what the message is for, then pick the category: UTILITY only for an existing order, booking or request with no offer; MARKETING for offers, news or re-engagement. Never AUTHENTICATION.
2. Write the body (max 1024 characters). Use `{{1}}`, `{{2}}`… in order, never at the very start or end, and give a realistic sample for every variable. Name: lowercase letters, numbers and underscores. For MARKETING, add an opt-out such as a "Stop promotions" quick reply.
3. Call `check_template`. Fix every item in `problems`, and apply the `suggestions` that make sense (promotional words in UTILITY, link shorteners, capitals). Check again until `ready_to_submit` is true.
4. Show the user the final name, category, language, text, samples and buttons.
5. If they want to review it later, or say nothing about submitting, call `save_template_draft`. It stays in WhatsInfinity and is not sent to Meta.
6. Call `submit_template` only after a clear yes to that exact text. Say that Meta usually reviews within minutes to a day, and that `list_templates` shows the result.
7. If a template was rejected, read its `rejection_reason` from `list_templates`, rewrite it under a new name, and repeat from step 3.
