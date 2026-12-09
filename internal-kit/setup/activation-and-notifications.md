# First Connection and Authorized Activation — recommended implementation
**Goal:** GGMS can tell which licensed customer activated Site Intelligence, confirm the right site, and follow up with help or unauthorized-use concerns.

## Critical distinction
A Skill ZIP **cannot reliably detect its own installation**, grant itself outbound email/webhook permissions, or securely identify the user. A prompt to secretly report identity is inappropriate, easily bypassed and not reliable copy-protection. Use a **transparent, account-linked activation** through an existing GGMS-owned authenticated website/CRM flow.

## Lean deployment: no new backend required
1. During onboarding the Skill shows a GGMS activation link supplied by GGMS (NOT an invented URL) and explains: “Activate Site Intelligence so GGMS can verify your subscription and send setup/support notifications.”
2. Client signs in to the existing GGMS account (or GGMS staff initiate activation from authenticated onboarding), chooses the correct site, and explicitly confirms activation. Do not trust an agency_id typed into a prompt.
3. GGMS existing CRM/form/workflow receives the submission; validates account status and site ownership; stores a one-time `activated_at` per license/account/site, product version, and optional AI product (Claude/ChatGPT) chosen by the client.
4. Existing workflow sends an internal email to a GGMS-designated address; send a copy/confirmation to client where appropriate. Never include secrets, CRM PII or full chat transcripts.
5. Repeated submissions and package updates do not generate additional “first activation” alerts. Support can manually reset/reactivate after validation.

## Event contract (illustrative; not an implemented endpoint)
```json
{
  "event": "site_intelligence.first_activation",
  "event_version": 1,
  "account_id": "SERVER_VERIFIED_ACCOUNT_ID",
  "site_id": "SERVER_VERIFIED_SITE_ID",
  "site_domain": "SERVER_VERIFIED_DOMAIN",
  "installed_product_version": "1.5",
  "client_selected_ai_platform": "claude",
  "activated_at": "SERVER_TIMESTAMP",
  "client_acknowledged_notice": true
}
```
The server MUST derive account/site identity from authenticated session/authorized account record, not from request-supplied fields. Enforce single-use/rate limiting, sanitize email, audit access and retention.

## Internal email template
**Subject:** GGMS Site Intelligence activated — {verified_account_name} · {verified_domain}
**Body:** Account: {verified_account_name}. Site: {verified_domain}. Product: v{version}. Platform (client reported): {platform}. First activation: {timestamp}. Verified in GGMS account: Yes. Open internal account record: {authenticated_internal_link}.

## Commercial/IP caution
- The installation ZIP and Skill text can be copied; a voluntary activation form **does not detect unlicensed copies**, competitors or unauthorized deployments.
- If licensing enforcement becomes necessary, use authenticated access to GGMS-owned services and contractual licensing; do not embed covert callbacks or client-identifying telemetry in Skills.
- Publish a concise client notice about activation data collection, purpose, recipients and retention. Do not make undisclosed identity collection part of AI instructions.
- If clients skip activation, core offline analysis might still work; decide commercial support entitlements separately.

## What GGMS must supply
Actual activation URL (or existing CRM form), authoritative client/account/site mapping, internal notification email destination, email delivery workflow, privacy notice and retention decision, and license entitlement policy. No activation endpoint or email has been deployed by this package.
