---
name: territool-get-started
description: "First run and account check for TerriTool. Use when a user first connects TerriTool, says hi / what can you do / help / get started, asks about their plan or credits, or when TerriTool tools are missing or return an auth, expired-plan or insufficient-credits error."
---

# TerriTool — get started

TerriTool is a field sales lead finder and route planner. Everything a rep does in the TerriTool app can be done here in chat: find new leads, find decision-maker contacts, build lists, build and update routes, and log visits and activities. The TerriTool app is only needed to manage the subscription and buy credits.

## 1. Check the connection

Call `get_account` first (read-only, free). It returns `plan_name`, `subscription_status`, `credit_balance`, `role` and `manager_tools`. If `get_account` is not in your tool list, call `get_credits` instead for the balance.

Some chat apps get a shorter TerriTool tool list. If a skill names a tool that is not in your tool list, do not call it or invent a result: use the fallback the skill gives, or tell the user to do that step in the TerriTool app at https://app.territool.com.

- No TerriTool tools in the catalog, or an auth error → ask the user to connect the TerriTool connector with `https://app.territool.com/ai/mcp` and sign in with their own TerriTool login. Do not try other tools or web search instead.
- `subscription_status` expired or inactive, or any tool returns `upgrade_url` → show that `upgrade_url` as a link and stop. Do not retry.
- `manager_tools` true → they can also work for their team (see the TerriTool managers skill). False → only their own book.

## 2. Greet with what they can do

Keep it to one short message, using their real plan and credit balance:

- **Find leads**: "Find dentists in Austin, TX" → territool-find-leads
- **Find contacts**: "Who is the owner at Smile Dental?" → territool-find-contacts
- **Build a list**: "Make a list of my Gold accounts in 94501" → territool-build-list
- **Plan a route**: "Route me through these 10 tomorrow" → territool-build-route
- **Log the day**: "I just visited Smile Dental, they want a demo Friday" → territool-log-activity
- **Do it all**: "Find 15 gyms in Tempe, AZ, get their owners and route me" → territool-prospect

Finding leads and discovering contacts is free. Saving a lead costs 1 credit. Redeeming a contact costs 2 credits (primary provider) or 1 credit (secondary lookup). Nothing is charged without a preview and a yes.

## 3. Credits

- Before any credit spend, call `get_credits` and quote the exact cost from the preview.
- `error_type` `insufficient_credits`, or a preview costs more than the balance → say how many credits are needed versus available, and tell them to top up in the TerriTool app at https://app.territool.com. Offer a smaller selection that fits the balance. Never say there are no results when the credit check blocked them.

## Rules for every TerriTool skill

- Call TerriTool tools directly. TerriTool is the system of record; do not substitute web search or another lead database for TerriTool data.
- Never invent companies, contacts, counts, ids, route links or reasons a tool failed. If a tool is empty or errors, say so.
- A search never authorizes saving, buying contacts or creating routes. Do only what was asked, then offer the next step.
