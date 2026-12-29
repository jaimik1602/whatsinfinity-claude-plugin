# WhatsInfinity for Claude

Work your [WhatsInfinity](https://whatsinfinity.com) WhatsApp CRM from Claude. This plugin connects Claude to the
WhatsInfinity MCP server and adds six skills.

## What you need

A WhatsInfinity account. Only the account owner can connect; team member accounts cannot.

## Connect

Install the plugin, then sign in when Claude asks. You choose **view only** or **view and change** on the
WhatsInfinity consent page.

## Skills

- **daily-briefing**: chats waiting, follow-ups due, pipeline value
- **weekly-sales-report**: leads by source, win rate, message delivery, team results
- **follow-up-cleanup**: clear overdue follow-ups one by one
- **import-contacts**: add contacts or leads from an Excel or CSV file into groups, every column kept as custom fields, rows without a number kept too; preview, confirmation and undo
- **create-template**: write a WhatsApp template, check it against Meta's rules, save a draft or submit it for approval
- **build-flow**: plan a follow-up flow from your approved templates within your plan's limits

## What it sends and what it never does

The plugin contains only text instructions and the address of one server, `https://whatsinfinity.com/mcp/v1`.
It runs no code on your computer.

- WhatsInfinity never returns phone numbers, email addresses or WhatsApp message text to Claude.
- Claude cannot send WhatsApp messages or broadcasts through it, or add customers to a flow.
- A template is submitted to Meta only after you agree to its final text; a draft stays in WhatsInfinity.
- If you paste a contact list to import it, those names and numbers pass through Claude. To avoid that, use the
  upload link instead.

Guide: https://whatsinfinity.com/help/claude

Privacy: https://whatsinfinity.com/privacy#ai-assistants
