---
name: territool-find-contacts
description: "Find decision-maker contacts (owner, manager, buyer) with email and phone for saved TerriTool companies, redeem them with credits, or add a person the user already knows. Use for 'who runs X', 'get me the owner's email', contact enrichment, or decision-maker lookups."
---

# TerriTool — find contacts

Mirrors TerriTool **Find Contacts** on a company: discover (free) → pick → redeem (credits).

## A person they already know

`add_contact` with `company_id` (or `company`) and `contact_name`, plus any position, email, phone. Free. Not a note and not `buy_contacts`.

## Discover (free)

1. The company must be saved. Find it with `search_companies` (typos are fine). If it is only an AI lead, save it first (territool-find-leads).
2. `find_contacts` with `company_id`, optionally `position` (e.g. owner, sales) or `name`. One call queries the primary provider and then the secondary lookup by itself: do not ask before the secondary lookup and do not stop after the primary.
3. Show each candidate's name, title and source. Candidates are unverified: flag any whose company or title looks wrong, and do not recommend those for redemption.
   More people than shown: if `pagination.total_pages` is above the current page, offer the next page with `find_contacts` and `page`.
4. `contact_count` 0 with a `position` or `name` filter → run `find_contacts` once more without the filter and say you widened the search. Still 0 → quote `primary_message` and list `existing_contacts`. `error_type` `insufficient_credits` → the credit check blocked discovery; it does not mean there are no contacts. `error_type` `provider` → the lookup failed; offer to retry.

Many companies (a route, list or city): `find_contacts_bulk` gives counts only, up to 10 companies per page. A 0 there is not final: run `find_contacts` on that company before saying there is nobody.

## Redeem (2 credits primary, 1 credit secondary)

1. `get_credits`.
2. `buy_contacts` with `company_id`, `discovery_id` and the chosen `contact_ids`. This first call is a preview: show names and total credits, then wait. A preview is not approval.
3. After an explicit yes to those contacts and that cost, repeat the same selection with `confirm_all=true`, `confirm_token` and a new `idempotency_key`. If the result is uncertain, retry with the same key and the same arguments; never make a new key for a retry.
4. Poll `get_contact_purchase_status(job_id)` until `done`, then check `result.success` and `result.saved_count`. Report exactly what was saved.

`discovery_id` expires after 30 minutes and `confirm_token` after 15 minutes. If either has expired, discover again.
