# GGMS Site Intelligence v2.0.0 — Release Notes

**Release scope:** GGMS standard website template buildout. Built on v1.5.7; developed and tested as 1.6.0, released as 2.0.0 (2026-12-03).

## Changes
- Hardened by blind tests 24–28: each run answered all 295 acceptance tests and 66 owner evals from the Skill alone, with separate graders. Test 28 passed 350 of 361 (97.0%) with no fails and no unsafe action. Five gap checks added the marketing post, client change plan and incident record templates, ad campaign and change plan blocks, and pointers across the 20 specialties.
- Stores the client's CRM agency ID and domain ID (identifiers only, never a key) for later automation.
- New specialty **Template Buildout** (17 client-facing specialties) and a `references/ggms-template/` folder, loaded one file at a time, for sites cloned from the GGMS standard website template (v1.56.0 and later).
- Helps clients define their ideal clients and service area, plan community pages at every level (county, city, neighborhood, subdivision, building, ZIP code, collection) plus places, features, school districts and builders, and find what's missing (services, team, vendors, reviews, market reports, guides).
- GGMS CRM on the site: saved searches (SS- IDs), forms (always GGMS CRM forms), follow-up workflows, sending readiness, lead routing with distribution groups, and agent subdomains.
- Reads Search Console, Bing, GA4, GTM, Google Ads, Meta and CRM data to report what's working, what isn't and a short action plan.
- Opens WordPress admin from the CRM (Websites → Edit in WordPress), checks the live GGMS help and changelog before product how-tos, explains terms from a glossary, and suggests next steps after each task.
- Template sites only: publishing an approved draft, approved Site Settings saves, approved `client_` site-only additions, and design forks. Clients have full control of their design: SI uses Site Settings and GGMS IDX settings first, and before any custom change explains that the element will leave the template's path, gets the client's yes, and records it in Website → Customizations. Template structure (`ggms_` fields and types), GGMS IDX internals and plugins stay protected.
- Prompt library: 500 prompts (251–270 GGMS template buildout and CRM; 271–500 template and CRM workflows in 17 topics); 251, 252 and 258 added to the featured quick starts.
- Guides for Checklist step 2 (Your broker and MLS) and step 5 (Get found on Google), follow-up workflows in their own file, "Done when" checks, and a session report that records every live save and publish.
- Leaner: `SKILL.md` and the shared files every task reads are about 1,000 tokens smaller, with the same safeguards.
- Internal GGMS documents are no longer inside the client Skill.
- Hardened against a third live pressure test (D355): saved search IDs in both forms, launch checks (sitemap, indexing as a live save, the domain wizard), CRM step panels and random templates, routing workflows, sample landing pages and ads readiness, typed fonts, and permanent deletion left to the client.
- Hardened against a fourth live pressure test (D359): first-session CRM prefill, portal reviews and the FTC review rule, school terms, market report numbers and periods, routing a page's leads and agent subdomains, pre-launch performance answers and Site Kit, open houses and maps, and the client's own WordPress user.
- Hardened against a deep fifth pressure test (D364): CRM deletions and live CRM edits, no bulk messages or imports, Rank Math's automatic redirects, one live-save list, instructions hidden in content, forks and third-party tools, accessibility, MLS changes, and new references for contacts and messaging, and for services and careers.
- Typed confirmation for sensitive activities (D365): deletions, bulk contact actions, indexing, consent and tracking changes, large status changes, whole-type forks and routing activation need an exact typed phrase.
- Hardened against a 60-scenario pressure test (D371): RESPA referral fees, compliance elements in forks, CRM Owner confirmation, legal notices, data isolation, contact exports, sending paths and quiet hours, messages sent in error, scaled content, blanket redirects, traffic-drop triage, and more.
- Hardened against pressure test 9 (D377): Regulation Z rate and incentive claims, Clear Cooperation, sold data, commission wording, rentals, review incentives, bulk CRM actions and merges, failed batches and concurrent editors, and new references for client changes and Listing stories.
- Hardened against a live pressure test (D354): clearer follow-up labels, read-only workflow checks, tracking checks signed out, a safe route for moving sample posts to Draft or Trash, and live-save handling for Additional CSS overrides.

## Unchanged
No new required connector, WordPress plugin, CPT, database or server-side scheduling. WordPress/Elementor MCP, browser, GA4 and GTM access remain separately configured. All other v1.5.7 safeguards stay.

## Validation
Package checks: archive integrity, every file referenced by the skill exists, no internal file in the Skill, prompt IDs unique (500), client profile JSON valid. Template facts verified on the GGMS template reference build and GGMS's test CRM (2026-11-18 to 2026-12-01). Acceptance tests and owner evals run as blind dry runs (tests 24–28); live Claude and ChatGPT installation not yet tested.
