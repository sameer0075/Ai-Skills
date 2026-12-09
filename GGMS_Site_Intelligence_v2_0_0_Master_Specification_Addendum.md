# GGMS Site Intelligence v2.0.0 — Master Specification Addendum (since v1.5.7)

## Architecture
- Specialties: 17 client-facing (adds **Template Buildout**). Shared components: 15 (unchanged).
- New reference folder `references/ggms-template/` (23 files, 00–90), read only through `specialties/template-buildout.md`, one file at a time.
- `SKILL.md` slimmed to about 870 words: Dispatch first checks for a template site; optional guides moved to a "Load on demand" table.
- The common execution contract lives once, in `shared/coordination.md`; specialties point to it. `shared/efficiency.md` is the single source for request limits.
- New `templates/session-report.md` (live saves with old and new values, pages published, CRM items, declined hints, next steps).
- Internal GGMS files (commercial decisions, GA release addendum, GGMS inputs, activation design) are no longer in the client Skill; they ship in the bundle's `internal-kit/`.
- Client profile: new `buildout` section (template version, business facts, brokerage, online profiles, ideal clients, service areas, goals, connections incl. Search Console/GA4/Bing/GTM/Ads/Meta, Checklist progress, site additions, declined hints).
- Capability matrix: ACF abilities, GGMS CRM in the browser, WordPress admin via CRM, Search Console/Bing/GA4 access.

## Policy changes
- **Draft-only exception, template sites only:** publishing a draft after the client sees its preview and approves it by name; Site Settings and taxonomy term saves one at a time after approval of exact old and new values (old values recorded first); approved `client_` site-only additions; acknowledged design forks. Never: unpublishing or deleting without asking, in-place edits of the template's originals (templates, components, header, footer, global classes, variables, shared Custom CSS), copying the header or footer, `ggms_` ACF structure, GGMS IDX internals, plugins.
- **Design control (owner, 2026-12-01):** the client has full control of their design. SI uses Site Settings and the GGMS IDX settings first. A change no setting controls is a **fork**: SI tells the client the element leaves the template's path (named settings stop applying; template updates and fixes no longer reach it), gets their yes for that element, builds a copy (`Client – …`) or an override in Appearance → Customize → Additional CSS (header, footer, hero, site-wide styles), and records it in the template's new Website → Customizations field (`site_customizations`), which GGMS update recipes and later sessions read.
- **Forms:** GGMS CRM forms and the GGMS CRM Form widget only; follow-up workflow (Form Submitted) strongly recommended for every form; missing-form and no-follow-up checks.
- **Authentication:** WordPress admin is opened from the CRM's Websites → Edit in WordPress button; no WordPress passwords in chat.
- **CRM content:** the template's CRM is a GGMS test account; nothing in it is assumed to exist in a client's CRM.
- **Onboarding boundary:** sending domain, numbers, A2P 10DLC, MLS approval, domain cutover, Ads/GTM accounts belong to GGMS onboarding; SI checks and explains.
- **Pathways (owner, 2026-12-01):** one table of the preferred route and fallback per job; CRM work browser-only until the GGMS CRM MCP is connected (coming); no direct CRM API; WordPress MCP abilities that change shared settings or plugins aren't used.
- **Freshness:** check the live GGMS help center and changelog before giving product how-to steps.
- **Server load:** one set of limits in `shared/efficiency.md` for every GGMS site (budget, 1–2 s spacing, 3–6 page loads then pause, no routine cache clears, stop on a 429 and wait 3–5 minutes); evidence and template details in `50-server-load.md`.
- **Approvals:** come from the site admin signed in to the session; compliance wording still comes from the broker word for word. Undo after publishing is set back to Draft with the client's OK, never delete.
- **Live saves:** reload the screen just before saving; never save from a stale form.
- **Photos:** the client's own or licensed; uploaded by URL in batches of up to 5 or by the client; alt text required.
- **Component records:** on template sites only for `client_` additions, forks and new forms with workflows; content posts go in the session report.
- **Next-step hints:** up to three, from any prompt tier, with reason and prompt; declined hints not repeated, and saved in the profile when the client wants them skipped later.

## Routing
SKILL.md dispatch adds: building out, growing or measuring a GGMS standard template site → `specialties/template-buildout.md`. Pointers added in Site Onboarding, CRM Intelligence, Listing Intelligence, Data Analyst, Conversion Optimizer and Content Strategist.

## QA
`qa/ACCEPTANCE-TESTS.md` adds 38 template buildout tests and is retitled v2.0. Owner evals (40) ship outside the skill.

## Legacy
- CRM Areas (Featured Areas, Areas Page) are legacy functionality that is going away (owner, 2026-12-01). SI never recommends, sets up or buys them; template community pages are the area pages.
