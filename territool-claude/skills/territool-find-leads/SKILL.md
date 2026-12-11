---
name: territool-find-leads
description: "Find and save new business leads in a US city or ZIP with TerriTool AI Find Leads. Use for prospecting, lead lists, 'find me restaurants / dentists / gyms in <city>', ICP or target-account searches, or saving leads from a search into the TerriTool address book."
---

# TerriTool — find leads

Mirrors TerriTool **AI Find Leads**: Where → Who → hunt → review on the map → save.

## 1. Collect only what is missing

- **Where**: a city (New York, NY or Alameda, CA) or a 5-digit ZIP (94501), in the user's own words. `CA` means California. TerriTool looks the name up as a city in the same city list the website uses. A state alone (Montana), "near me" or a region is not enough: ask for a city or ZIP. Never invent one, and never infer it from saved routes or coverage.
- **Who**: the business type and any exclusions ("independent coffee shops, no chains"). Optional: their own company website (`company_website`) for a better match.
- Managers only: `radius_miles` 1–10 (default 1.0) and which rep it is for (`salesperson_id` from `list_team`). Field reps omit both.

If the user already gave these, do not ask again.

## 2. Hunt (free)

- One `find_ai_leads` call per request, even for two business types: put both in `sell_description` so every lead lands on one map. Use the user's own words for the business type; do not rewrite it into a long description.
- If it returns `territory_ambiguous` or `territory_not_found` with `options`, show those options and ask which one. For `territory_state_only`, ask for a city or ZIP. Do not switch to a ZIP of your own choosing: a ZIP search covers only about 3 miles.
- Tell the user the place searched (`territory_used`), and pass on `territory_note` if present.
- It returns `company_list` in the same call. Call `resume_ai_lead_search` only if `in_progress` is true. To show a finished hunt again, use `get_ai_lead_search` if it is in your tool list; otherwise show the results from the earlier call.
- Do not start a second hunt unless they change the city or business type: an unsaved hunt is replaced and cannot be saved later.
- Show a short table: name, address, rating, website, phone, source. Missing fields are unknown, not empty. The chat card already shows the map; do not draw another.

## 3. Save (1 credit per lead)

Only when the user asks to save:

1. `get_credits`.
2. `save_ai_leads` with `search_id` (and `names` or `limit` for a subset). The first call is always a preview, even for one company. Show the companies, `assignment_target` and `credits_required`, then stop and wait.
3. After a clear yes, repeat the identical call with `confirm_all=true` and the preview's `confirm_token`. Changing names or limit invalidates the token.
4. Read back `assigned_leads`, then `search_companies` to confirm they are saved.

Never use `add_company` for AI hunt results (that is for a place they walked into).

## 4. Offer the next step

After saving, offer, without doing them: find decision-makers (territool-find-contacts), put them on a list (territool-build-list) or route them (territool-build-route).
