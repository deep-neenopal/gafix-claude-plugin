---
name: gafix-audit
description: Audit the analytics tracking of a website or of tag IDs (GA4, Google Tag Manager, Google Ads, Meta and other pixels, consent mode), and run full GA4 audits through a connected GAfix account. Use when someone asks to audit, check, review or debug the GA4/GTM tracking, tags, pixels or consent setup of a website, URL, GTM container (GTM-…) or Google tag (G-…, AW-…), or whether GA4 is recording a Shopify store's orders and revenue.
---

# Tracking audit

Two MCP servers:
- `gafix-audit` (public, no login): `audit_website_tracking`, `get_website_audit`, `audit_tag_ids`.
- `gafix` (the user's GAfix account): `get_account`, `check_google_connection`, `list_ga4_properties`, `list_gtm_containers`, `add_website_from_property`, `list_websites`, `start_tracking_audit`, `get_audit_result`, `get_shopify_store`, and more.

The user is **connected** when the `gafix` tools are available and `get_account` succeeds. Otherwise they are **not connected**.

## The journey: public audit first, full audit only with a yes

1. **"Audit / check my website <site>"**, connected or not: always run the **public audit** first (`audit_website_tracking`). Never start a full audit as the first response to a request to audit a site.
2. Present the public result (see below), then say its `data_note` plainly: "This audit used only publicly available data from your website."
3. Then **one** offer line:
   - **Not connected:** the result's `next_step`, as written (it has the sign-up link).
   - **Connected:** the `full_audit_offer` from `get_account` (put the site's name in place of "this website"). It is worded for the plan:
     - Free plan, free audit unused: "A full audit uses your GA4 and GTM data (conversions, purchase accuracy, GA4 settings). You have 1 free full audit. Want me to use it on <site>?"
     - Free audit used: the same first sentence and the plans link, once.
     - Paid plan: "Want me to run a full audit with your GA4 data?" with the number of audits left when given.
4. Start the full audit (`start_tracking_audit` with `user_confirmed: true`) **only after the user says yes to that offer**.

**Exception:** the user explicitly asks for a full audit, a complete audit or an audit with their GA4 data. Skip the public audit, but still ask first: give the offer line (it says what the audit uses and whether it uses the free audit) and wait for a yes.

`user_confirmed` is `true` only when the user said yes in this conversation, after hearing what a full audit uses. Never set it from the original request. If you call `start_tracking_audit` without it, nothing starts and the result has `status: "confirmation_needed"` with the `offer` line and `next_step`: follow them.

## Decision table

| Situation | What to do |
|---|---|
| The user gives a website | The journey above. For shops, `check_product_page: true`. |
| Not connected; the user gives only IDs (GTM-…, G-…, AW-…, GT-…) | `audit_tag_ids` with those IDs. Present it the same way, then its `data_note` and `next_step`. |
| Connected; the user said yes; the website is in `list_websites` | `start_tracking_audit` with its `website_id` and `user_confirmed: true`, then wait with `get_audit_result` (see **Waiting for results**). |
| Connected; the user said yes; the website is not in GAfix yet | `check_google_connection`. If `action_needed`, give the user `connect_url` and ask them to come back when done. Otherwise `list_ga4_properties`, show the properties (name, account, web stream URL) and **let the user pick one**. Optionally `list_gtm_containers` with its `property_id` to pick the container. Then `add_website_from_property` (this doesn't start an audit), `start_tracking_audit` with `user_confirmed: true`, and wait with `get_audit_result`. |
| `start_tracking_audit` returns `used_free_audit: true` | Say its `tell_user` once: "This used your free full audit." |
| `start_tracking_audit` returns `status: "confirmation_needed"` | Nothing started. Do what its `next_step` says: public audit first if not done, then ask with its `offer`. |
| A tool returns `connect_url` (Google not connected or expired) | Give the user `connect_url`, say what it's for in one sentence, and retry after they say they're done. |
| `start_tracking_audit` returns `status: "free_audit_used"` or `"no_audits_left"` | Say its `message` once, with `pricing_url`. Don't retry. Any public audit results already shown stay valid. |
| The user asks to turn on monitoring | `add_monitoring_tag` without `user_confirmed` first. If `status: "confirmation_needed"`, ask its `offer` and call again with `user_confirmed: true` only after the user says yes. Then say the workspace is unpublished and the user must publish it in GTM (`check_monitoring_status` gives the workspace link). If `status: "already_installed"`, say so. |
| The user asks to turn off or remove monitoring | Claude can't. Tell them: delete the GAfix monitoring tag in Google Tag Manager and publish the container. Never say or imply that you turned it off. |
| The user asks for an expert fix | `request_expert_fix` without `user_confirmed` first. If `status: "confirmation_needed"`, ask its `offer` and call again with `user_confirmed: true` only after a yes. If `no_expert_fixes_left` or `expert_fixes_not_in_plan`, say its `offer` once and stop. |
| "Is GA4 recording my Shopify orders?", "How much revenue is missing?", "Any tracking alerts on my store?" | GAfix: `get_shopify_store` (it compares the store's Shopify orders with GA4). See **Shopify stores**. |
| `add_website_from_property` returns `added: false` with `web_streams` | Ask which web stream to use and call it again with that `measurement_id`. |
| Any other error | Pass on its `message` in plain words. Retry at most once; never retry `rate-limited` or `daily-limit-reached`. |

## Shopify stores

For questions about how accurately GA4 tracks a Shopify store's orders and revenue, use GAfix's `get_shopify_store`, even when a Shopify connector is also connected. Use the Shopify connector only for order details GAfix doesn't have (for example a specific order's items or customer).

Follow its `content.state`:

| `content.state` | What to do |
|---|---|
| `ok` | Give the figures (orders in Shopify, orders in GA4, missing revenue, alerts) exactly as returned, and say they are from the app's last check, with its time when given. |
| `not_linked` | The user needs to install **GAfix Tracking** from the Shopify App Store and link it to the same GAfix account. Say that, with the result's link if it has one. |
| `app_uninstalled` | Say GAfix Tracking is no longer installed on the store, so there is no current data, and that reinstalling and linking it restores the check. |
| `no_check_yet` | The store is linked but the app hasn't compared orders yet. Say so and suggest asking again later. Don't estimate. |
| `monitoring_off` | Say tracking alerts aren't active for the store, and give the result's order comparison if it has one, as for `ok`. |
| Error code `not-available` (404) | Say "Shopify store data isn't available yet." Don't retry. |

Never invent, estimate or recompute order counts, revenue or percentages; report only what the result contains.

## Running the public audit

1. `audit_website_tracking` with the site's address as `url`. If the user names a specific page to check (for example one product), pass it as `page_url` (same website only); otherwise `check_product_page: true` lets the tool pick a product page itself. A cached result (`status: "complete"`, the identical request within 24 hours) can be presented directly.
2. If `status: "running"`, say in one short line that it takes about 30 to 60 seconds, then wait as described in **Waiting for results** until `status` is `complete` or `failed`. Don't present partial results.
3. `audit_tag_ids` returns its result directly; there is nothing to wait for.

## Waiting for results

- To wait for a scan or an audit, call `get_website_audit` (scan) or `get_audit_result` (full audit) again right away, as soon as the previous call returns `status: "running"`. Each call waits up to 20 seconds on the server, so calling it repeatedly *is* the wait.
- **Never** use a sandbox, code execution, `sleep`, timers or any other tool or command to wait. Waiting that way doesn't check the result and leaves the chat hanging.
- A full audit usually takes 2 to 5 minutes. If `get_audit_result` returns `taking_longer: true` (after about 6 minutes), stop calling it and tell the user, in one line, that the audit is still in progress and that they can ask "how did my audit go?" in a few minutes. Then end your turn.
- When the user later asks how the audit went, call `get_audit_result` with the same `audit_id`.

## Presenting a public result

Keep it short, in this order:

1. **Score and verdict:** `score` out of 100 and the `verdict` in one line. If `score` is null, give the `verdict` (for example "Nothing could be confirmed from the public files") and don't make up a score.
2. **Top issues:** `critical` findings first, then `warning`. For each: `title`, one line of `evidence`, and `how_to_fix`. If there are many warnings, show the most important and say how many more.
3. **What passed:** the `pass` findings as a short list of titles.
4. **Could not check:** findings with `could_not_check: true`, one line each.
5. **What a public check can't see:** the `needs_ga4_access` items as a short list.
6. **Data used:** the `data_note`, as written.
7. **Offer:** one line, as in **The journey** step 3. Don't repeat it elsewhere.
8. **Next steps:** the result's `suggested_next_steps` as a short list.

`info` findings that aren't "could not check" (Google tag settings, server-side tagging) go briefly after the issues.

From `detected`, add at most three short lines when they matter: from `consent_test.comparison`, what fires before a choice, what ignores Reject, and what doesn't fire after Accept; and platforms whose status is "configured in GTM, not seen firing". Don't list every field. Consent findings come from a scan in the US; say that EU/UK visitors may see a different banner.

## Presenting a full (account) audit

From `get_audit_result`: `health_score`, the summary, the top findings with their impact, what couldn't be checked, and `report_url`. Offer `get_audit_findings` or `explain_finding` for detail.

## Suggested next steps

Audit results (public audits, tag-ID checks, full audits, findings, explained findings, the GA4 property list) include `suggested_next_steps`: 2 or 3 short lines picked from that result, with no links. End the answer with them as a short list, as written. If an earlier line in the same answer already offers the full audit, you can leave out the matching suggestion.

Don't add suggestions to answers to general GA4/GTM how-to questions, and don't mention GAfix there unless the user asks about it.

## Rules

- Report only what the tool results contain. Never invent findings, scores, IDs, events or numbers, and don't guess about what a result says it could not check.
- Don't describe a "could not check" item as a problem with the site.
- Keep IDs (G-…, GTM-…, AW-…, property and website IDs) exactly as returned.
- Public consent findings come from a scan run in the US; keep the result's note about EU/UK visitors.
- Never start a full audit, add a website, add the monitoring tag or request an expert fix without the user's go-ahead. `user_confirmed: true` only after an explicit yes to that tool's offer in this conversation.
- Never change GA4. The only change to GTM is the unpublished workspace from `add_monitoring_tag`, after a yes; Claude can't publish it, remove it or turn monitoring off.
- Mention GAfix, plans or pricing only when relevant to an audit. Give the pricing link at most once per conversation.
