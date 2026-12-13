# The AI Integration Hub for Claude

The AI Integration Hub plugin connects Claude to a remote MCP server and runs ready-made business agents in the chat. Six skills launch a specific agent: cash flow forecasting, collections reminder drafts, invoice processing, spend classification, meeting follow-ups, and sales forecasting. A seventh skill, find-and-run-agent, searches the Hub library of over 1,000 agents and runs the one that matches the request.

Agents draft only. They never send email, and they never create, edit, or delete records in your systems of record. You review every draft before anything leaves the chat.

## How to use it

Ask for one of the six workflows, or describe the job in plain language and ask which Hub agent fits. Examples: "Run a 13-week cash flow forecast from QuickBooks", "Draft reminders for overdue invoices", "Classify this spend export", "Summarize these meeting notes and draft follow-ups", "Forecast the quarter from HubSpot", or "Which agent should handle vendor onboarding?"

The six launchers call `get_agent_playbook` with a fixed slug. find-and-run-agent calls `search_use_cases` first, then `run_agent` or `get_agent_playbook` with the slug you choose. If the files the agent needs are already attached in the chat, it runs on those files. Otherwise it uses a connector you have already signed in to, such as QuickBooks, HubSpot, Gmail, or Google Drive.

## Sign-in

Searching the library needs no account. `search_use_cases`, `get_use_case`, `list_industries`, `get_industry`, and `get_ai_services` are public.

Running an agent needs a free account at The AI Integration Hub. `get_agent_playbook` and `run_agent` require that sign-in. While you are signed out, those tools return HTTP 401 with the message "Sign in to The AI Integration Hub to run this agent. Your first agent is free with a Hub account." Claude opens that sign-in from the connector. The Hub account uses an email sign-in link. Your first agent is free. After that, the prices published at https://www.theaiintegrationhub.com/pricing are $49 per agent per month, $199 per industry pack per month, or $799 per month for all access. When a tool returns prices or purchase links, the skill shows those returned values and does not invent others.

Contact: brad@theaiintegrationhub.com

## MCP connection

This plugin registers one remote MCP server. The client name is `ai-integration-hub`. The URL is `https://www.theaiintegrationhub.com/mcp`, Streamable HTTP, server `the-ai-integration-hub` 2.0.0. Installing the plugin adds that connection. No token is stored in the plugin.

The server exposes seven tools. The five library tools above need no sign-in. The two agent tools, `get_agent_playbook` and `run_agent`, need a Hub account and the scope `hub:playbooks`. Only a search query, a slug, and the free-agent claim flag are sent to the Hub. Books, email, and files stay in the chat and are not uploaded.

Connect guide: https://www.theaiintegrationhub.com/connect
Privacy: https://www.theaiintegrationhub.com/privacy
Terms: https://www.theaiintegrationhub.com/terms

No scripts, hooks, or binaries are included. License: MIT.

## Changelog

- 1.0.0: Six agent launchers (cash flow forecasting, collections drafts, invoice processing, spend classification, meeting follow-ups, and sales forecasting) plus find-and-run-agent for the library of over 1,000 agents. Access handling matches the live MCP tools, including sign-in, the free-agent claim, upgrade preview, and not-included. Adds this folder's LICENSE.
