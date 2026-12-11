---
name: territool-log-activity
description: "Log and update visits, meetings, calls, reminders, appointments, notes and account status in TerriTool, and add new places the rep walked into. Use for 'I just visited…', 'log a call', 'remind me Friday', 'change that meeting', 'mark them Gold / High Priority', 'add a note', or 'add this store I found'."
---

# TerriTool — log activity and update accounts

Mirrors the TerriTool company page: activities, notes, status, contacts.

Find the company first with `search_companies` or `view_company` (name or id). Use real ids from the response.

## Activities (Meeting, Call, Visit, Reminder, Appointment)

- New → `add_activity` with `company_id`, `note`, `note_type`, `date` (YYYY-MM-DD) and optional `time` (HH:MM). Resolve "Friday" or "tomorrow" to a real date and say which date you used.
- See them → `view_activities` (optional `company_id`); they come back as today, upcoming and past.
- Change one → `view_activities` first to get its `id`, then `edit_activity` with `id`, `note`, `note_type`, `date` and `time`. All five are required, so carry over the fields they did not change.

## Visits on a route

They say they were there → `mark_visited` with `company_id` and the `route_id` from `get_active_route` (or from `view_route` / `view_routes` if `get_active_route` is not in your tool list). Then offer to log what happened as a Visit activity.

## Notes

Add → `add_note` (`company_id`, `note`). Read → `get_notes`. Edit → `update_note` with `note_id` from `get_notes`. Delete → `delete_note`: the first call previews, then `confirm=true` after a yes. If `get_notes`, `update_note` or `delete_note` is not in your tool list, you can still add notes; tell them to read, edit or delete notes on the company page in the TerriTool app at https://app.territool.com.

## Status and people

- High Priority, Gold, Active, Idle, Potential, Reject, Unclassified → `set_company_status`, not a note.
- A person they met → `add_contact` (free), not a note.

## A place they walked into

Not saved yet → `add_company` with name and address or city (free). Add `route_id` to drop it onto today's route; it re-optimizes and returns `route_url`. Do not use `save_ai_leads` for this.

Several updates in one message ("visited A, B wants a demo Friday, mark C Gold") → do each with the right tool, then give one short summary.
