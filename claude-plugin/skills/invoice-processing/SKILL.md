---
name: invoice-processing
description: Use when the user asks to read vendor invoices, capture invoice data, match invoices to purchase orders or receipts, or prepare invoices for review. Launches The AI Integration Hub agent "Intelligent Invoice Processing Workflow".
---

# Intelligent Invoice Processing Workflow

Source: https://www.theaiintegrationhub.com/ai-use-cases/accounting/intelligent-invoice-processing-workflow

Catalog prompt: `intelligent-invoice-processing-workflow`, "Read new invoices and prepare them for review".

This skill is a thin launcher. The full agent playbook is delivered by The AI Integration Hub after sign-in. This file does not contain the playbook.

## Rules (always)
- Hub agents draft only. Never send email. If the playbook calls for email, create a Gmail draft and tell the user it is a draft.
- Read only on systems of record. Never create, edit, or delete records in Intuit QuickBooks or another accounting system. Never create, post, or approve bills, and never schedule or make a payment. Prepare the data for the user to review.
- Never edit or delete the user's existing Google Drive files.
- Do not upload the user's business data to the Hub. Files attached in the chat stay in the chat. Only the slug and the claim flag go to the Hub for this tool.
- Do not invent numbers, prices, links, or playbook steps. If data is missing, say what is missing.

## Step 1: Get the playbook (always first)
Before checking any connector, call the AI Integration Hub tool `get_agent_playbook` with `{"slug": "intelligent-invoice-processing-workflow"}`. Read the JSON it returns and follow the matching branch.

- **`access: "full"`:** go to Step 2 and follow the playbook's steps and rules exactly, including a regulated-data sentence when the rules include one. Say that sentence before reading the user's data. Do not tell them a vendor is covered.
- **HTTP 401, or `access: "preview"` with `reason: "signed_out"`:** tell the user this agent needs a free Hub account and to sign in through the connector when Claude shows Sign in to The AI Integration Hub. Sign-in is an email link from the Hub. Share `preview` and `message` when the tool returned them. After sign-in, call the tool again. Do not run the workflow from memory.
- **`access: "free_claim_available"`:** the first agent of their choice is free. Ask whether they want this one. Only after they say yes, call `get_agent_playbook` again with `{"slug": "intelligent-invoice-processing-workflow", "claim": true}`. Never set `claim` without that yes.
- **`access: "preview"` with `reason: "upgrade"`:** show the `preview`, the `prices` object, and `purchaseUrl`, `packPurchaseUrl`, and `allAccessPurchaseUrl` exactly as returned. Quote no other price or link. Stop.
- **`access: "not_included"`:** show the `message` exactly as returned, including the plans link, then stop. Do not add a price or a checkout link.
- **Error, or no playbook for that slug:** say this use case does not have an agent yet, share the source page above, and stop. Do not run the workflow from memory.

## Step 2: Check connectors
Expected: Gmail and Intuit QuickBooks. Google Drive only if the playbook asks for it. Use the playbook's list if it differs. If the invoices are already attached in this chat, run on those files and do not require a connector. Do not upload them. If a required connector is missing and the files are not attached, name that connector and ask the user to connect it under Settings or Customize, then Connectors, or to attach the files. Do not say the launch was blocked when the files are already in the chat.

## Step 3: Run it now
Run the workflow from the returned playbook on the user's own data. Cite https://www.theaiintegrationhub.com/ai-use-cases/accounting/intelligent-invoice-processing-workflow in the output. The result is a review packet in the chat, not a bill posted to accounting.

## Step 4: Offer the schedule
Offer the schedule the playbook suggests. Create it through Claude's scheduled tasks only after the user confirms. Do not create it without that confirmation.
