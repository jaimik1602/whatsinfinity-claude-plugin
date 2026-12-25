---
name: build-flow
description: Plan and build a WhatsApp automation flow in WhatsInfinity (timed follow-up sequence) from approved templates, within the plan's limits. Use when the user wants a nurture, follow-up, reminder, abandoned cart, after-purchase or win-back sequence.
---

# Build a flow

1. Find the goal: new lead, follow-up after a quote, visit reminder, abandoned cart, after purchase, or win back. Call `suggest_flow` with it.
2. Read `limits`. If `flows_included` is false or `flows_left` is 0, say so and stop; the plan can be changed in WhatsInfinity.
3. For each step, use a template from `matching_templates`, or check `list_templates` for a better approved one. If a step has `no_match`, offer to create the template with the create-template skill first; the flow can only use it once Meta approves it.
4. Step 1 must be a template. Text, button and media steps only reach customers who messaged in the last 24 hours, so use templates for anything that must arrive. Turn on `business_hours_only` for marketing steps.
5. Fill every template variable: the customer's name, a fixed text, or a customer field.
6. Show the plan as a short table (step, wait, template, variables) and get a yes, then call `create_flow`. Waits count from the previous step.
7. Say that nobody is in the flow yet: customers join it in WhatsInfinity (Customers, a group, or a chatbot "start flow" step). Give the `app_url`.
8. To change a flow, call `get_flow`, then `update_flow`. If it says customers are already in the flow, tell the user how many and ask before passing `apply_to_active`.
