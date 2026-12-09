# GGMS Site Intelligence — Current Release Notes

**Release:** v1.5 GA documentation alignment (2026-11-11)  
**Commercial status:** Generally available; included in every GGMS package.  
**Optional managed service:** Managed Site Intelligence — $500/month additional. Scope and service levels not yet approved.  
**Client deployment artifact:** One consolidated Claude-format Skill ZIP containing 16 client-facing specialties and 10 shared components.  
**AI portfolio:** Claude, ChatGPT, Gemini, and **Cursor (fourth platform provisional; owner confirmation required)**. The present client installer is Claude-format; separate, verified installation flows for other AI products are not included.

## Commercial availability versus operational verification

General availability is a product/commercial decision, **not** certification that every connector, read/write operation, browser task, or AI platform works. Claims about specific operations must be qualified by their actual tested status. The installable Skill does not automatically provision MCP, grant browser access, persist a client profile, or send activation email.

## Current design

- No dedicated Site Intelligence WordPress CPT or Site Intelligence WordPress plugin.
- Existing WordPress permissions enforce authorization; draft editing requires tested capabilities and explicit approval. No autonomous publishing or unrestricted bulk edits.
- WordPress MCP Adapter and Elementor MCP are independently configured and scoped for each website.
- Browser support is optional and must be separately enabled by the user in an eligible environment.
- Server-efficiency guidance limits unnecessary/large AI requests; actual hosting safeguards remain server enforced.
- Client intelligence uses an approved, exportable profile with durable storage chosen during setup. There is no automatic persistent sync in the ZIP.
- First-connection email requires a disclosed, authenticated activation event through a GGMS-managed sender/workflow. No hidden tracking in Skills; it is designed, not deployed.
- Internal Network Operations and the full Accessibility Specialist are excluded from the customer-facing installer.

## Remaining validation / owner inputs

1. Confirm Cursor as fourth publicly named AI platform.
2. Define the $500/month managed deliverables and SLAs.
3. Provide verified GGMS IDX widget, URL, schema, and Elementor website-template behaviors.
4. Test MCP connections, draft permissions, browser capability, AI-product install flows, and representative website workloads.
5. Choose and test durable client-profile storage and activation/email integration.
6. Maintain platform-specific capability statuses: verified / setup required / unsupported / not tested.

## What's changed in this alignment

- Normalized client-facing Skill setup wording from limited pilot release to GA availability with capability-level testing.
- Retained truthful operational limitations and draft-only restrictions.
- Reconciled setup guidance and published a current release manifest.
- Did not fabricate integrations, third-party installers, live tests, or email notifications.
