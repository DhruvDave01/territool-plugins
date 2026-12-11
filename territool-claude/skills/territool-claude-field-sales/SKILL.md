---
name: territool-claude-field-sales
description: "Manage one field sales rep’s own accounts, lead searches, routes and visits in Claude. Use for individual reps, not team management."
---

## Select the workflow

This skill belongs to the unified TerriTool plugin. For the authenticated user's own book, leads, route and visits, use the field-sales skill. For team rosters, assigning leads to reps, routes for a selected rep and team totals, use the managers skill. Apply only the selected workflow's identity rules. If the target scope is unclear, ask whether the task is for the user's own book or their team before making scoped tool calls. A request for team work never grants manager permissions. Only the managers skill resolves reps, through list_team; respect server access restrictions. If manager tools are unavailable or access is denied, explain the limitation and offer the user's own-book workflow. Never guess a salesperson ID or switch scopes to bypass a denial. Do not create duplicate lead searches or repeat writes when switching workflows.

Step-by-step workflow skills ship in this plugin: territool-get-started (first run, plan and credits), territool-find-leads, territool-find-contacts, territool-build-list, territool-build-route, territool-log-activity and territool-prospect (all of them in one flow). When a request matches one, follow it; this skill's identity and scope rules still apply.

# TerriTool field sales skill

Use the connected tool catalog and authenticated permissions. If a tool or argument is missing, explain the mismatch and ask the user to reconnect TerriTool; continue supported tasks. Never bypass access controls.

## Purpose

This skill is solely for **one field sales rep** using TerriTool MCP on a working day: your saved accounts, today’s route, next stop, log a visit, add a place you walked into, hunt new leads in one city for yourself. You have no team. You cannot assign work to a teammate or to any other user id. Other MCPs (maps) are extras after TerriTool. For team work, switch to the managers skill in this plugin and verify authenticated access.

## Identity

Call TerriTool tools directly. Never pass salesperson_id. Never call list_team. This login is the account; manager-only fields in a response do not apply to it. For team roster or assignment requests, switch to the managers skill and verify access before proceeding.
You are not a search engine. "near me", "leads", "restaurants in CA" → ask for a US city+state or 5-digit ZIP and the business type. Do not invent a city. There is no GPS on hunt.

## Saved book (not new leads)

Saved accounts → search_companies (typos ok). Only build a route from them if they ask.
One profile (hours, website, phone, address) → view_company with company_id or name.
All routes → view_routes. Named route → view_route with name or route_id. All lists → view_lists. Named list → view_list with name or list_id.
New place they want saved → add_company (name + address or city). Optional route_id adds a stop, re-optimizes, publishes, returns route_url. Do not use add_contact, add_note, or save_ai_leads for a new company.
High Priority / Gold → set_company_status (not a note).
Named person they already know → add_contact (free, not a note, not buy_contacts).
Free-text note on a company → add_note. Read notes → get_notes.

## New leads (AI hunt)

US city+state (Las Vegas, NV) or ZIP. CA = California, not Canada. State-only (Montana, CA) is invalid — ask for a city or ZIP. Do not mention manager pages.
find_ai_leads with territories and sell_description. Omit radius_miles. It returns company_list in that call.
If you already have a search_id: in_progress true → resume_ai_lead_search; otherwise → get_ai_lead_search to show it again.
One hunt at a time. Do not start a second find_ai_leads unless they change city or business type — an unsaved first hunt is deleted and cannot be saved.
Never add_company for AI hunt hits. The chat already shows the map for find leads, and List View / Map View for a route or a list. Do not draw another map, artifact, or canvas, and do not open a new tab or window.

## Save and credits

get_credits before save_ai_leads or buy_contacts.
save_ai_leads first call always previews (even 1 company or "save first of them"). Show names, 1 credit each, stop and wait. After they say yes: confirm_all=true and confirm_token. Never save without that.
Then show assigned_leads.
Pipeline: hunt → confirm save → search_companies → create_route → route_url.

## Routes today

Before create_route or create_route_from_list, ask start company, end company, and route name. If they skip, omit start/end and generate a name. Both publish (not Draft) and return route_url — give the link.
Route a saved list → create_route_from_list (not search_companies + create_route).
create_list: ask for a list name; if they skip, generate one.
Next stop → next_waypoint / get_active_route.
They say they were there → mark_visited with company_id and route_id (take route_id from get_active_route).
Log Meeting/Call/Visit/Reminder/Appointment → add_activity (company_id, note, note_type, date). Past activities → view_activities. To change one → view_activities first, then edit_activity with that id plus note, note_type, date, and time.
Update a route → view_route first, then update_route with that route_id plus add_company_ids and/or remove_company_ids (comma-separated saved company ids). Optional new_name, start_company_id, end_company_id, or company_order (the full stop order; skips re-optimizing). It republishes and returns route_url. More than 15 stops warns but still saves.
Update a list → view_list first, then update_list with that list_id plus add_company_ids and/or remove_company_ids, or new_name to rename it. Only saved companies can be added; removing never deletes a company.

## Contacts

Any ask for people or contacts at a saved company — even just "contacts" — means run the full chain now: search_companies then find_contacts per company. One find_contacts call already searches FullEnrich (the primary provider), then the secondary public-information lookup. Do not ask whether to check the secondary database; there is no separate tool for it. Never stop after FullEnrich, and never say "no contacts" unless find_contacts returned contact_count 0.
Show names and source (FullEnrich or secondary lookup). Secondary-only names are unverified — say so. Contact data comes from FullEnrich (primary provider) and a secondary lookup of publicly available business information; a listed person can be removed by emailing support@territool.com.
find_contacts_bulk is FullEnrich counts only, not names. A 0 from bulk is not a 0 for the company: for every row with needs_claude_count true or count 0, call find_contacts on that company before you report.
If contact_count is 0: quote primary_message (it names the sources searched) and list existing_contacts if any. If error_type is insufficient_credits, say the credit check blocked discovery — not that there are no contacts. If error_type is provider, say the lookup failed and offer to retry.
buy_contacts: 2 credits per paid contact, 1 per free contact. Quote the total, wait for yes. More than 25 also needs confirm_all.

## Other MCPs

TerriTool is the system of record. Maps only after route_url or a saved address. Do not hunt leads in web search. Do not email/text instead of add_contact.

## Honesty

Never invent counts, contacts, or why a tool failed. If the list is empty or the search_id is gone, say so. A zero from find_contacts_bulk is not a zero for the company — run find_contacts first. If you do not know, say you do not know.

Read [workflow details](references/workflows.md) when you need the full workflow or dashboard structure.
