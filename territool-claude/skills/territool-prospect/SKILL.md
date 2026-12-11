---
name: territool-prospect
description: "End-to-end prospecting in TerriTool: find leads in a city, save them, get decision-maker contacts, put them on a list and build a route, in one guided flow. Use when a user asks for several of these at once, e.g. 'find 15 gyms in Tempe, get the owners and route me', or wants a ready-to-work territory."
---

# TerriTool — prospect end to end

The full TerriTool flow in one conversation, with one stop at each credit or publish step. Run only the stages the user asked for; offer the rest.

## 0. Gather once

Ask in a single message for whatever is missing: US city + state or ZIP, business type, how many leads, whether they want contacts (which titles), and whether they want a list and/or a route (start, end, name). Do not ask again for anything already given. Managers: also which rep (`list_team`, or "you decide" → `recommend_lead_distribution`).

## 1. Find → territool-find-leads

`find_ai_leads` once. Show the table and stop if they only wanted to look.

## 2. Save (credits)

`get_credits`, then a `save_ai_leads` preview for the chosen leads. Show the companies and cost, then wait. After yes, confirm with `confirm_all=true` and `confirm_token`. Verify with `search_companies` and keep the saved company ids.

## 3. Contacts (free discovery, paid redemption) → territool-find-contacts

For a handful of the saved companies (or the ones they name), `find_contacts` with their title filter. Show the candidates per company, then one `buy_contacts` preview per company with the total credits across all of them. Redeem only after a yes, then poll `get_contact_purchase_status`.

## 4. List → territool-build-list

`create_list` with the saved company ids and their list name (or a generated one).

## 5. Route → territool-build-route

`create_route_from_list` with that `list_id` (or `create_route` with the ids), using the start, end and name already collected. Give `route_url`.

## 6. Wrap up

One summary: leads found, leads saved, contacts redeemed, credits spent and remaining, list name, route name with `route_url`. If credits ran short at any step, stop there, say what is left to do, and point them to top up in the TerriTool app.

Never skip a preview to go faster, and never spend credits the user did not approve.

## Contact data: sources, legal basis and removal

The contact tools (find_contacts, find_contacts_bulk, buy_contacts) return business contact details (name, job title, work email, work phone) for people at a company the user has already saved in TerriTool.

- **Sources.** The primary source is FullEnrich, a business-contact data provider. When it has no match, TerriTool runs a secondary lookup of publicly available business information. Every result is labelled with its source, and secondary-only results are marked unverified. Contacts a user types in with add_contact come from that user.
- **Legal basis.** TerriTool holds and returns these details on the basis of legitimate interests in business-to-business sales outreach. Only professional contact details are returned; where a local law requires consent before contacting someone, the TerriTool customer making the contact is responsible for it.
- **Removal (opt-out).** Anyone listed can ask to have their details removed, or object to their use, by emailing support@territool.com with the subject "Remove my contact details". TerriTool then removes the person from contact results and saved accounts and forwards the request to its data provider.
