# The AI Integration Hub

[![The AI Integration Hub on AI Agents Listing](https://aiagentslisting.com/the-ai-integration-hub/badge.svg?claim=dc8882d7f392b36395947ade30e1d507)](https://aiagentslisting.com/mcp/the-ai-integration-hub)

The [AI Integration Hub](https://www.theaiintegrationhub.com) gives business owners ready-made AI agents that connect to Claude or ChatGPT and run in that account. [Over 1,000 agents are available now](https://www.theaiintegrationhub.com/agents). Connect them from [theaiintegrationhub.com/connect](https://www.theaiintegrationhub.com/connect).

Business owners use it to run ready-made agents inside their own Claude or ChatGPT account, and to search the library of AI use cases by industry and workflow.

The public library needs no account. Checked with `list_industries` on 29 November 2026, it has 18 industries, 104 sub-industries, and 1,003 use cases. That call also returns 7 function areas (HR & people, IT & security, Marketing, Sales, Accounting & finance, Procurement, and Customer support). Their use cases are part of the 1,003. Ask how AI can help a business, what to automate in a workflow, or which ideas fit an industry, and the connector returns specific, vetted use cases: the workflow it improves, how it works, the tools involved, and a link to the full write-up on [theaiintegrationhub.com](https://www.theaiintegrationhub.com).

Running an agent is a second step. `run_agent` and `get_agent_playbook` need a sign-in to The AI Integration Hub. The first agent is free with a Hub account. The agent runs in the chat. Business files stay in the chat.

Built for small and mid-sized business owners and their teams. Each agent reads a file the owner already keeps and prepares a draft they check before anything is sent or changed. Teams that want help setting things up can reach Integrated AI through the contact link on the site.

Operated by Integrated AI Solutions LLC.

This repository is listing metadata only. The server runs separately at the public endpoint below.

A Claude plugin bundle for the same connector is in [`claude-plugin/`](claude-plugin/). It packages six agent skills, a skill that searches the library and runs an agent, and the remote MCP server. Submit that folder from [claude.ai/directory/manage](https://claude.ai/directory/manage) as a plugin bundle, with plugin path `claude-plugin`. This repository does not submit that listing.

| | |
| --- | --- |
| Endpoint | `https://www.theaiintegrationhub.com/mcp` |
| Transport | Streamable HTTP |
| Protocol | `2025-06-18` (`initialize` on 29 November 2026) |
| Server | `the-ai-integration-hub` 2.0.0 |
| Auth | Two-tier. Library tools need no account. `run_agent` and `get_agent_playbook` need a Hub account. |
| How to connect | [theaiintegrationhub.com/connect](https://www.theaiintegrationhub.com/connect) |
| Registry name | `com.theaiintegrationhub/use-cases` |

## Authentication

Two tiers, confirmed against the live endpoint on 29 November 2026.

Library tools need no account and no API key: `search_use_cases`, `get_use_case`, `list_industries`, `get_industry`, and `get_ai_services`. When a library tool takes an argument, that argument is a search query or a slug. `search_use_cases` with no token returned results.

`get_agent_playbook` and `run_agent` need a Hub account. Their tool metadata declares OAuth with scope `hub:playbooks`. A call with no token does not return a tool result. It returns HTTP 401 and:

```
WWW-Authenticate: Bearer error="invalid_token", error_description="Sign in to The AI Integration Hub to run this agent. Your first agent is free with a Hub account.", scope="hub:playbooks", resource_metadata="https://www.theaiintegrationhub.com/.well-known/oauth-protected-resource/mcp"
```

The body is `{"error":"invalid_token","error_description":"Sign in to The AI Integration Hub to run this agent. Your first agent is free with a Hub account."}`. Sign in to The AI Integration Hub through the client connector. The first agent is free with a Hub account.

Clients discover the authorization server from `https://www.theaiintegrationhub.com/.well-known/oauth-protected-resource/mcp`. That document names resource `https://www.theaiintegrationhub.com/mcp`, authorization server `https://www.theaiintegrationhub.com`, bearer tokens in the `Authorization` header, and scope `hub:playbooks`. `initialize` also sends `Link: <https://www.theaiintegrationhub.com/.well-known/oauth-protected-resource/mcp>; rel="oauth-protected-resource"`.

## Tools

Seven tools, from `tools/list` on 29 November 2026. Server `the-ai-integration-hub` 2.0.0. Descriptions in the table are the live `description` strings.

The five library tools are annotated `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`. `get_agent_playbook` and `run_agent` are annotated `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`.

| Tool | Description |
| --- | --- |
| `search_use_cases` | Search 1,000+ vetted AI use cases by keyword, industry, or business workflow (e.g. 'invoice', 'dental', 'customer support'). Use when someone asks how AI can help their business, wants AI ideas for an industry, or looks for automation opportunities. Also use it to find the slug before get_agent_playbook or run_agent. Returns titles, summaries, and links. Public: no sign-in. |
| `get_use_case` | Full detail for one use case by slug: the problem, how the AI workflow works, tools, implementation notes, and source link. |
| `list_industries` | All industries and sub-industries covered, with use-case counts. Use to browse or when the user's industry is unclear. |
| `get_industry` | Top AI use cases for one industry or sub-industry, with links. |
| `get_agent_playbook` | Agent playbook for one published use case, by slug. Signed-out calls are an HTTP 401 so the client can open Sign in to The AI Integration Hub; the library tools stay public. After sign-in the JSON access field is full (follow the playbook, then offer its schedule only if the user confirms), free_claim_available (ask, and set claim true only after the user says yes), preview with reason upgrade (show preview, prices, and the purchase links exactly, then stop), or not_included (show the message and the plans link exactly, then stop). If the needed files are attached in the chat, run on those and do not upload them. An error means that slug has no agent. Do not invent the playbook or a price. The user's business data stays in the chat. |
| `run_agent` | Launch a published Hub agent by name or slug. Use when the user asks in plain language or opens an agent prompt. Pass slug when you know it, or name for their words. Same access states as get_agent_playbook: full, free_claim_available (claim true only after they say yes), preview upgrade, not_included (show the message and the plans link exactly, then stop), and a sign-in challenge when signed out. access choose means several matches: ask which one, then call again with that slug. If the needed files are attached in the chat, run on those. Otherwise use a connector. Offer the schedule only after they confirm. Does not upload business data. |
| `get_ai_services` | The Hub has over 1,000 ready-to-run AI agents that small businesses run in their own Claude or ChatGPT account, read-only. Consulting is an optional extra: AI enablement, process reengineering, custom AI builds, and AI strategy consulting, with starting prices and a contact link. Use this when the user asks for an AI consultant or help implementing. |

### Arguments

From the same `tools/list` input schemas.

| Tool | Arguments |
| --- | --- |
| `search_use_cases` | `query` (required, 1–200 characters). Optional `industry` (area or sub-industry slug, such as `accounting`, `hvac`, or `home-trade/hvac`). Optional `limit` (integer 1–20, default 10). |
| `get_use_case` | `slug` (required), such as `shipper-past-due-invoice-collections`. |
| `list_industries` | None. |
| `get_industry` | `slug` (required): area slug, sub-industry slug, or `area/sub-industry`. |
| `get_agent_playbook` | `slug` (required), such as `sales-forecasting`. Optional `claim`: set `true` only after this tool has offered that slug as the account's one free agent and the user says yes. |
| `run_agent` | Optional `slug` when one is already known. Optional `name` for the user's words. Optional `claim`: set `true` only after the user agrees this is their one free agent. |
| `get_ai_services` | None. |

## Prompts

`prompts/list` is live. On 29 November 2026 it returned 1,001 prompts and no `nextCursor`. None of them take arguments. Each prompt is one agent a client can offer to run:

| Field | Meaning |
| --- | --- |
| `name` | Use-case slug, such as `3pl-new-client-onboarding-and-rate-card-setup`. |
| `title` | Agent title. |
| `description` | Tells the client to run that agent. The live shape is `Run the Hub agent {title}. {short action}`. |

Example from that list:

| Field | Value |
| --- | --- |
| `name` | `3pl-new-client-onboarding-and-rate-card-setup` |
| `title` | AI for 3PL New Client Onboarding and Rate Card Setup |
| `description` | Run the Hub agent AI for 3PL New Client Onboarding and Rate Card Setup. Run the client setup draft |

Opening a prompt is a request to run that agent. Call `run_agent` with the prompt's `name` as `slug`. That call needs a Hub account, the same as any other `run_agent` call. The 1,001 prompts are the prompt catalog. The agent count to quote in prose is over 1,000 agents. The library count to quote is 1,003 use cases.

## Resources

`resources/list` returns two resources, both `application/json`. `resources/read` succeeds for both.

| URI | Description |
| --- | --- |
| `hub://industries` | The same map `list_industries` returns: areas, sub-industries, counts, and canonical URLs. |
| `hub://ai-services` | The same paid-help copy `get_ai_services` returns, including only starting-at prices. |

`resources/templates/list` returns one template, which is not in `resources/list`:

| Template | Description |
| --- | --- |
| `use-case://{slug}` | One published use case as JSON. Read `use-case://<slug>` after `search_use_cases`. The catalog is not listed because it is large. |

`resources/read` of `use-case://sales-forecasting` resolves to that use case (title, summary, and canonical URL). Find the slug with `search_use_cases` first. There is no directory of `use-case://` URIs in `resources/list`.

## Install

The same URL works in any client that speaks remote MCP over Streamable HTTP.

```
https://www.theaiintegrationhub.com/mcp
```

Leave the library tools unauthenticated. They answer with no Hub account. To run an agent, sign in when the client offers it, or when `run_agent` returns the 401 above. The first agent is free with a Hub account.

### Claude

Custom connectors are available on Free, Pro, Max, Ultra, Team, and Enterprise. Free plans are limited to one custom connector. Those are the plans named in [Anthropic's custom-connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) (checked 29 November 2026) and on [claude.com/pricing](https://claude.com/pricing). Claude connects from Anthropic's network, so the server must be public.

On Free, Pro, Max, and Ultra:

1. Open **Customize**, then **Connectors**.
2. Choose **Add**, then **Add custom connector**.
3. Name it **The AI Integration Hub**.
4. Paste `https://www.theaiintegrationhub.com/mcp`.
5. When Claude asks how people connect, choose **Sign in when needed**. Library tools work before a Hub account exists, and `run_agent` can open sign-in. **Sign in now** fits someone who already has a Hub account. **No sign in** still reaches the library tools. Agent tools then return the 401 until the connector is set to sign in.

On Team and Enterprise, an Owner or Primary Owner adds it first under **Organization settings**, **Connectors**, **Add**, **Custom**, **Web**, with the same URL and **Sign in when needed**. On Enterprise, a person whose custom role includes **Manage access to Libraries** can add it too. Members then connect it from **Customize**, **Connectors**.

Turn it on in a chat from the **+** menu, then **Connectors**.

Claude Code is on the paid plans (Pro, Max, Ultra, Team, and Enterprise). The Free plan does not include Claude Code. This command works:

```bash
claude mcp add --transport http the-ai-integration-hub https://www.theaiintegrationhub.com/mcp
```

The default scope is the current project. Claude Code calls that local scope: private to you, and only this project. Add `--scope user` to register it for all of your projects:

```bash
claude mcp add --transport http --scope user the-ai-integration-hub https://www.theaiintegrationhub.com/mcp
```

Adding the server does not require a token. When `run_agent` returns 401, sign in from `/mcp`, or run `claude mcp login the-ai-integration-hub`.

### Claude Desktop

Claude Desktop uses the same custom-connector flow as Claude. Remote connectors are stored on the Claude account and reached from Anthropic's servers, including when the desktop app is the client. Do not put this URL in `claude_desktop_config.json`; that file is for local stdio servers.

1. Open **Settings**, then **Connectors** (or **Customize**, **Connectors**).
2. Choose **Add custom connector**.
3. Name it **The AI Integration Hub**.
4. Paste `https://www.theaiintegrationhub.com/mcp`.
5. Choose **Sign in when needed**. Library tools work with no Hub account. Agent tools ask you to sign in. The first agent is free with a Hub account.
6. Enable the connector in a chat from **+**, then **Connectors**.

On a Team or Enterprise plan, an Owner or Primary Owner adds it first under **Organization settings**, **Connectors**, **Add**, **Custom**, **Web**. On Enterprise, a person whose custom role includes **Manage access to Libraries** can add it too.

### ChatGPT

On a Business, Enterprise, or Edu workspace, add a custom MCP server:

1. Open **Plugins**, then the plus button, then **Add custom MCP server**.
2. Enter the name **The AI Integration Hub** and the URL `https://www.theaiintegrationhub.com/mcp`.
3. Leave authentication empty if the only goal is the library. Review the risk notice, and create the app.

Some accounts still use **Settings**, **Apps**, **Advanced settings**, **Developer mode**, then the same URL.

Empty authentication reaches `search_use_cases`, `get_use_case`, `list_industries`, `get_industry`, and `get_ai_services`. `run_agent` and `get_agent_playbook` still return HTTP 401 until the user signs in to The AI Integration Hub. The first agent is free with a Hub account. If the workspace offers a sign-in for this custom server, use it before running an agent.

### Cursor

Marketplace installs use the plugin manifest in this repo (`.cursor-plugin/plugin.json` and root `mcp.json`). Submit the repository at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).

To add it by hand, put this in `~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project). The JSON matches root `mcp.json` and root `.mcp.json` in this repository:

```json
{
  "mcpServers": {
    "the-ai-integration-hub": {
      "type": "http",
      "url": "https://www.theaiintegrationhub.com/mcp"
    }
  }
}
```

Cursor treats a `url` entry as remote HTTP. You can also add the server from **Cursor Settings**, **MCP**. This block has no token. Library tools work immediately. Running an agent needs a Hub sign-in when the client handles the 401.

### VS Code

VS Code uses `servers`, not `mcpServers`, and requires `type`. Add this to the user MCP config or to `.vscode/mcp.json`:

```json
{
  "servers": {
    "the-ai-integration-hub": {
      "type": "http",
      "url": "https://www.theaiintegrationhub.com/mcp"
    }
  }
}
```

Or run **MCP: Add Server** from the Command Palette and choose HTTP. Use the tools from Copilot Chat in agent mode. Library tools need no account. `run_agent` returns 401 until you sign in to The AI Integration Hub.

### Windsurf

Windsurf (Devin Desktop) Cascade reads a remote server from `serverUrl`. Add it under **Settings**, **Tools**, **Windsurf Settings**, **Add Server**, or edit the MCP config:

- macOS and Linux: `~/.config/devin/mcp_config.json` (or `$XDG_CONFIG_HOME/devin/mcp_config.json`)
- Windows: `%APPDATA%\devin\mcp_config.json`

```json
{
  "mcpServers": {
    "the-ai-integration-hub": {
      "serverUrl": "https://www.theaiintegrationhub.com/mcp"
    }
  }
}
```

`url` is accepted in place of `serverUrl`. The editor's own discovery file is separate: `~/.codeium/windsurf/mcp_config.json` (stable) or `~/.codeium/windsurf-next/mcp_config.json` (Next). The same JSON works there. Refresh MCP servers after saving. Library tools need no account. `run_agent` returns 401 until you sign in to The AI Integration Hub.

## Example prompts

These are questions to type in chat. They are not the `prompts/list` catalog above. Questions 1–5 should call library tools, which need no account. Question 6 should call `run_agent`, which asks for a Hub sign-in when there is no token.

1. How can AI help a dental practice?
2. How can AI help my auto repair shop?
3. Give me AI ideas for reducing invoice reconciliation work at a courier company.
4. List the industries the AI Integration Hub covers.
5. I want an AI consultant to help implement this — what services are there?
6. Run the sales forecast agent

These should not call it, or should not invent an action the connector cannot take:

1. Write me a poem about the ocean.
2. What's the weather in Boston?
3. Book me a meeting with a consultant for tomorrow at 3pm. `get_ai_services` can return the contact link. The connector cannot book the meeting. Agent output stays a draft in the chat.

## Privacy and support

- Privacy policy: [https://www.theaiintegrationhub.com/privacy](https://www.theaiintegrationhub.com/privacy)
- Support: [admin@theaiintegrationhub.com](mailto:admin@theaiintegrationhub.com)
- Connect guide: [https://www.theaiintegrationhub.com/connect](https://www.theaiintegrationhub.com/connect)

The server instructions say not to upload the user's business data. Only a search query, a slug, and the free-agent claim flag go to the Hub. Files attached in the chat stay in the chat.

## Listing files

| File | Purpose |
| --- | --- |
| `.cursor-plugin/plugin.json` | Cursor Marketplace manifest. `mcp.json` stays at the repo root, which is where Cursor discovers a single-plugin repository. `version` matches the live server, 2.0.0. |
| `mcp.json` | Remote HTTP server for the Cursor plugin (`type: http`). |
| `.mcp.json` | Claude Code project config (`mcpServers`, `type: http`). claudeai.directory reads this leading-dot file for install details. Separate from the Cursor plugin `mcp.json`. Do not remove it. |
| `server.json` | Official MCP Registry manifest (`com.theaiintegrationhub/use-cases`). `version` matches the live server, 2.0.0. The `description` matches the live `serverInfo.description`. |
| `glama.json` | Glama maintainer claim for `bpweber1`. |
| `claude-plugin/` | Claude plugin bundle: `.claude-plugin/plugin.json`, `.mcp.json`, skills, `LICENSE`, and `logo.png`. Plugin path for the Claude directory is `claude-plugin`. |
| `assets/logo.png`, `assets/logo.svg` | Icons copied from the live site (`/icon-512.png`, `/icon.svg`). |

There is no `smithery.yaml`. Smithery's current publish flow for a hosted server is the public URL itself: open [smithery.ai/new](https://smithery.ai/new) and enter `https://www.theaiintegrationhub.com/mcp`, or run `smithery mcp publish` with that URL. A `smithery.yaml` `startCommand` is not how Smithery documents remote URL servers.

Publishing `server.json` to the official registry still needs a DNS TXT proof for `theaiintegrationhub.com`. This repo does not contain that key.

## License

The MIT license in this repository covers the listing metadata. Copyright Integrated AI Solutions LLC. The connector implementation lives in a separate private repository.
