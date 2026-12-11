# TerriTool for Claude

TerriTool is a field sales CRM. This plugin teaches Claude how to work your TerriTool account through the TerriTool connector: look up saved accounts by city, ZIP or name, open a company's profile and notes, hunt new leads in a US city or ZIP with AI and save them after a credit preview, discover and redeem decision-maker contacts, build and publish optimized driving routes, get the next stop while driving, mark visits and log meetings, calls and activities. Managers also get their team roster, territory coverage, a territory-based proposal for distributing a lead hunt across reps, routes published for a named rep, and team-total KPIs for a period with the team activity feed, which Claude can render as an Artifact. Manager reporting is team totals only, with no per-person figures.

One plugin for individual field sales reps and managers. Version 1.1.1.

Built-in workflow skills, one per TerriTool flow, so it works from the first message: territool-build-list, territool-build-route, territool-find-contacts, territool-find-leads, territool-get-started, territool-log-activity, territool-prospect. Start with "what can you do?" and Claude checks your plan and credits, then walks you through finding leads, finding contacts, building lists and routes, and logging your day. The TerriTool app is only needed for your subscription and credits.

Use the field-sales skill for your own accounts, leads, routes and visits. Use the managers skill for team assignments, rep routes and team totals. The authenticated TerriTool account and server permissions determine access; installing both skills does not grant a manager role. Credit-consuming actions (saving AI leads, redeeming contact details) always show a preview with the exact credit cost and run only after you confirm; credits come from your existing TerriTool plan and no payment details are collected.

What the plugin runs, sends and fetches: it contains skills (Markdown) only, no hooks, scripts or local servers. Every tool call goes to the TerriTool MCP server below over HTTPS with the OAuth token Claude obtains when you sign in. Nothing is sent anywhere else and nothing is downloaded. The skills may suggest your own other connectors (for example Claude in Chrome to check a lead's website, or a maps connector for directions) as optional extras; those run under your own settings and are not part of this plugin.

## Contact data: sources, legal basis and removal

The contact tools (find_contacts, find_contacts_bulk, buy_contacts) return business contact details (name, job title, work email, work phone) for people at a company the user has already saved in TerriTool.

- **Sources.** The primary source is FullEnrich, a business-contact data provider. When it has no match, TerriTool runs a secondary lookup of publicly available business information. Every result is labelled with its source, and secondary-only results are marked unverified. Contacts a user types in with add_contact come from that user.
- **Legal basis.** TerriTool holds and returns these details on the basis of legitimate interests in business-to-business sales outreach. Only professional contact details are returned; where a local law requires consent before contacting someone, the TerriTool customer making the contact is responsible for it.
- **Removal (opt-out).** Anyone listed can ask to have their details removed, or object to their use, by emailing support@territool.com with the subject "Remove my contact details". TerriTool then removes the person from contact results and saved accounts and forwards the request to its data provider.

Requires an active TerriTool subscription (https://www.territool.com). Manager tools require the TerriTool manager role.

The plugin uses one MCP connection at https://app.territool.com/ai/mcp, the same server as the TerriTool connector in the Claude directory. Sign in with your own TerriTool account when Claude asks. No credentials are included.

Guide: https://app.territool.com/claude-plugin/ · Support: https://www.territool.com/faq · Privacy: https://app.territool.com/claude-plugin/privacy/ · Terms: https://app.territool.com/claude-plugin/terms/ · Email: support@territool.com

## Install in Claude Code

```
/plugin install territool --marketplace DhruvDave01/territool-plugins
```
