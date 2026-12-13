---
name: spend-classification
description: Use when the user asks to standardize vendor names, clean up a vendor list, or classify spend by category or GL code. Launches The AI Integration Hub agent "AI Spend Data Classification and Vendor Standardization".
---

# AI Spend Data Classification and Vendor Standardization

Source: https://www.theaiintegrationhub.com/ai-use-cases/procurement/spend-data-classification

Catalog prompt: `spend-data-classification`, "Classify this spend export and standardize vendor names".

This skill is a thin launcher. The full agent playbook is delivered by The AI Integration Hub after sign-in. This file does not contain the playbook.

## Rules (always)
- Hub agents draft only. Never send email. If the playbook calls for email, create a Gmail draft and tell the user it is a draft.
- Read only on systems of record. Never recode, merge, or edit vendors or transactions in QuickBooks or another accounting system. Propose classifications for the user to review.
- Never edit or delete the user's existing Google Drive files.
- Do not upload the user's business data to the Hub. Files attached in the chat stay in the chat. Only the slug and the claim flag go to the Hub for this tool.
- Do not invent numbers, prices, links, or playbook steps. If data is missing, say what is missing.

## Step 1: Get the playbook (always first)
Before checking any connector, call the AI Integration Hub tool `get_agent_playbook` with `{"slug": "spend-data-classification"}`. Read the JSON it returns and follow the matching branch.

- **`access: "full"`:** go to Step 2 and follow the playbook's steps and rules exactly, including a regulated-data sentence when the rules include one. Say that sentence before reading the user's data. Do not tell them a vendor is covered.
- **HTTP 401, or `access: "preview"` with `reason: "signed_out"`:** tell the user this agent needs a free Hub account and to sign in through the connector when Claude shows Sign in to The AI Integration Hub. Sign-in is an email link from the Hub. Share `preview` and `message` when the tool returned them. After sign-in, call the tool again. Do not run the workflow from memory.
- **`access: "free_claim_available"`:** the first agent of their choice is free. Ask whether they want this one. Only after they say yes, call `get_agent_playbook` again with `{"slug": "spend-data-classification", "claim": true}`. Never set `claim` without that yes.
- **`access: "preview"` with `reason: "upgrade"`:** show the `preview`, the `prices` object, and `purchaseUrl`, `packPurchaseUrl`, and `allAccessPurchaseUrl` exactly as returned. Quote no other price or link. Stop.
- **`access: "not_included"`:** show the `message` exactly as returned, including the plans link, then stop. Do not add a price or a checkout link.
- **Error, or no playbook for that slug:** say this use case does not have an agent yet, share the source page above, and stop. Do not run the workflow from memory.

## Step 2: Check connectors
Expected: a spend export in Google Drive, or the file attached in the chat. Intuit QuickBooks and Gmail only if the playbook asks for them. Use the playbook's list if it differs. If the export is already attached in this chat, run on that file and do not require a connector. Do not upload it. If a required connector is missing and the file is not attached, name that connector and ask the user to connect it under Settings or Customize, then Connectors, or to attach the file. Do not say the launch was blocked when the file is already in the chat.

## Step 3: Run it now
Run the workflow from the returned playbook on the user's own data. Cite https://www.theaiintegrationhub.com/ai-use-cases/procurement/spend-data-classification in the output. Leave the proposed vendor names and categories for the user to apply.

## Step 4: Offer the schedule
Offer the schedule the playbook suggests. Create it through Claude's scheduled tasks only after the user confirms. Do not create it without that confirmation.
