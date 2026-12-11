---
name: territool-build-route
description: "Build, show, update, reorder or delete optimized TerriTool driving routes, and drive them stop by stop. Use for 'route me through…', 'plan my day', 'add X to my route', 'remove a stop', 'what's my next stop', or turning a list into a route."
---

# TerriTool — build and update routes

Mirrors TerriTool **Routes**: pick saved companies → optimize → publish → drive. Every create or update publishes the route (Published, not Draft) and returns `route_url`; always give that link.

## Show

- All routes → `view_routes`. One route → `view_route` with `name` (partial or typo is fine) or `route_id`.
- Today's route → `get_active_route`; if it is not in your tool list, `view_routes` and ask which route they are driving. Next stop while driving → `next_waypoint` (optional GPS `latitude`/`longitude`).

## Create (only when asked)

1. Stops must be saved companies: `search_companies` by city, ZIP or name, or a saved list. Unsaved AI leads must be saved first (territool-find-leads).
2. Ask only for what is missing: start company, end company and route name. If they skip, omit the start and end (TerriTool picks a short tour) and generate a name. Do not ask again for anything they already said.
3. From companies → `create_route` with `company_ids` (plus `name`, `start_company_id`, `end_company_id`). From a list → `create_route_from_list` with `list_id`. Keep a route to 15 stops or fewer unless they ask for more.
4. If it times out, call `view_routes` before retrying: the route may already exist.

## Update

Always `view_route` first so you have the `route_id` and current stops.

- Add stops → `update_route` with `add_company_ids` (saved company ids).
- Remove stops → `update_route` with `remove_company_ids`.
- New start or end → `start_company_id` / `end_company_id`. Rename → `new_name`.
- Their own order → `company_order` (the full list of company ids in order; skips re-optimizing).
- New place they want on the route that is not saved yet → `add_company` with name, address or city, and `route_id`.

The route is re-optimized (unless `company_order` is given), republished and `route_url` returned. More than 15 stops warns but still saves.

## Delete

`delete_route` with `route_id`. The first call previews the name and stop count and deletes nothing; wait for a yes, then call again with `confirm=true`. It deletes the route, not the companies. If `delete_route` is not in your tool list, tell them to delete it in the TerriTool app at https://app.territool.com.

## On the road

Visited a stop → `mark_visited` with `company_id` and `route_id`. Log what happened → territool-log-activity.

Managers: pass the rep's `salesperson_id`; one rep per route, and all stops must be that rep's companies.
