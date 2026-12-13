---
name: find-and-run-agent
description: Use when the user wants to find, compare, or run an agent from The AI Integration Hub, or asks how AI can help a business, industry, or workflow. Searches the Hub library of over 1,000 agents with the Hub MCP tools and runs the matching agent after a free Hub sign-in.
---

# Find and run a Hub agent

The AI Integration Hub publishes a library of over 1,000 ready-to-run agents. This skill searches that library with the Hub MCP tools and runs the agent the user picks. It does not invent agents, prices, or links.

The plugin also has six direct launchers (cash flow, collections, invoice processing, spend classification, meeting follow-ups, and sales forecast). Use this skill when the request is broader than those six, or when the user asks which agent fits.

Server: `ai-integration-hub` at `https://www.theaiintegrationhub.com/mcp`. Checked live, it exposes these seven tools and no others.

| Tool | Sign-in | Arguments |
| --- | --- | --- |
| `search_use_cases` | No | `query` (required, 1–200 characters). Optional `industry` (area or sub-industry slug, such as `accounting` or `home-trade/hvac`). Optional `limit` (integer 1–20, default 10). |
| `get_use_case` | No | `slug` (required). |
| `list_industries` | No | None. |
| `get_industry` | No | `slug` (required): area slug, sub-industry slug, or `area/sub-industry`. |
| `get_ai_services` | No | None. Consulting options only. Use when the user asks for an AI consultant or help implementing. |
| `get_agent_playbook` | Yes | `slug` (required). Optional `claim` (boolean). |
| `run_agent` | Yes | Optional `slug`, optional `name`, optional `claim`. Pass `slug` when one is known, or `name` for the user's words. |

Library tools are read-only. `get_agent_playbook` and `run_agent` are not read-only annotations, and they still must not send messages or write to the user's systems. A signed-out call to either agent tool is HTTP 401, not a tool result. The body is `{"error":"invalid_token","error_description":"Sign in to The AI Integration Hub to run this agent. Your first agent is free with a Hub account."}`.

## Rules (always)
- In prose, describe the library as over 1,000 agents. Do not state a prompt-catalog count.
- Quote only titles, summaries, counts, prices, and links that a tool returned. Do not invent a use case, a slug, a price, or a URL.
- Do not upload the user's business data. Only a search query, a slug, and the claim flag go to the Hub. Files attached in the chat stay in the chat.
- Hub agents draft only. Never send email. If a playbook calls for email, create a Gmail draft and say it is a draft. Read only on systems of record. Never create, edit, or delete records there.
- Do not claim a ranking for the library or for a single agent.
- `get_ai_services` cannot book a meeting. It can return a contact link. Share that link and stop.

## Step 1: Search the library
Call `search_use_cases` with the user's words as `query`. Add `industry` only when they named an industry and you know its slug. If the industry is unclear, call `list_industries` and, after they pick one, `get_industry` with that slug.

Show the returned titles, summaries, and links. Ask which one to run when more than one could fit. If the tool returns nothing, say so and stop.

To explain one result before running it, call `get_use_case` with its slug. Opening a catalog prompt is a request to run that agent: use the prompt's `name` as the slug.

## Step 2: Run the agent
When the slug is known, call `run_agent` with `{"slug": "<slug>"}`, or call `get_agent_playbook` with that slug. When only their words are known, call `run_agent` with `{"name": "<their words>"}`.

Read the JSON and follow the matching branch. The same access states apply to both tools, except `choose`, which is a `run_agent` result.

- **`access: "full"`:** follow that playbook's steps and rules exactly, including a regulated-data sentence when the rules include one. Say that sentence before reading the user's data. Do not tell them a vendor is covered. Then go to Step 3.
- **HTTP 401, or `access: "preview"` with `reason: "signed_out"`:** tell the user to sign in to The AI Integration Hub through this connector. A free Hub account uses an email sign-in link, and the first agent is free. Share `preview` and `message` when the tool returned them. After sign-in, call the tool again. Do not run the workflow from memory.
- **`access: "free_claim_available"`:** the first agent of their choice is free. Ask whether they want this one. Only after they say yes, call the same tool again with `claim` set to true. Never set `claim` without that yes.
- **`access: "preview"` with `reason: "upgrade"`:** show the `preview`, the `prices` object, and `purchaseUrl`, `packPurchaseUrl`, and `allAccessPurchaseUrl` exactly as returned. Quote no other price or link. Stop.
- **`access: "not_included"`:** show the `message` exactly as returned, including the plans link, then stop. Do not add a price or a checkout link.
- **`access: "choose"` (`run_agent` only):** several agents matched. Show those matches and ask which one. Then call `run_agent` again with that slug.
- **Error, or no playbook for that slug:** say this use case does not have an agent yet. Share the public page when `search_use_cases` or `get_use_case` returned one. Stop.

## Step 3: Run on their data
Check the playbook's connectors only when the needed data is not already in the chat. If the files are attached, run on those files and do not upload them. If a required connector is missing and the files are not attached, name that connector and ask the user to connect it under Settings or Customize, then Connectors, or to attach the files.

Run the playbook on the user's own data. Cite the playbook's source URL. Offer the schedule the playbook suggests, and create it only after the user confirms.
