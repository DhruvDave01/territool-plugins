---
name: territool-build-list
description: "Create, view, rename, add to, remove from or delete saved TerriTool lists of companies. Use for 'make a list of…', 'add X to my list', 'take Y off the list', 'show my lists', or organizing saved accounts into groups."
---

# TerriTool — build and update lists

Mirrors TerriTool **Lists**. Lists hold saved companies only; deleting or editing a list never deletes a company.

## Show

- All lists → `view_lists` (ids, titles, company and contact counts).
- One list → `view_list` with `name` (partial or typo is fine) or `list_id`.

## Create

1. Find the companies with `search_companies` (city, ZIP or name). Unsaved AI leads must be saved first (territool-find-leads).
2. Ask for a list name only if they did not give one; if they skip, generate a short name (e.g. "Austin dentists – Dec").
3. `create_list` with `name` and comma-separated `company_ids`. Read back the name and count.

## Update

Always `view_list` first so you have the `list_id` and current company ids.

- Add → `update_list` with `add_company_ids` (comma-separated saved company ids).
- Remove → `update_list` with `remove_company_ids` (ids that are on that list).
- Rename → `update_list` with `new_name`.

These can be combined in one call. Read back the new name and company count.

## Delete

`delete_list` with `list_id`. The first call previews the name and company count and deletes nothing; show it and wait. After a yes, call again with `confirm=true`. If `delete_list` is not in your tool list, tell them to delete it in the TerriTool app at https://app.territool.com.

## Next steps to offer

Route the list → `create_route_from_list` (territool-build-route). Count contacts on the list → `find_contacts_bulk` with `list_id` (territool-find-contacts).

Managers: pass the rep's `salesperson_id` on each call; a list and its companies must belong to the same rep.
