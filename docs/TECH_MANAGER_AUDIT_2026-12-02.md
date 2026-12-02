# Velo technical manager audit — 2 December 2026

## Executive status

**Not launch-ready.** The source repository is in a stable, CI-verified state as of 25 October 2026, but the hosted Beta release and provider integrations remain unaccepted. This report records a read-only review performed on 2 December 2026. It does not authorize deployment, hosted database changes, provider calls, invitations, publishing, or billing.

## Verified repository state

- Repository: `createwithnk/ai-social-manager`.
- Main HEAD: `5f515e682266921aab072ff39b3277c22654a199` (PR #3 merge, 25 October 2026).
- PR #3 (Velo Workspace Hub + four modules) is merged.
- PR #2 (approval/scheduling/access hardening) is also merged; older handoff text that says PR #2 is draft/unmerged is stale.
- Latest discovered successful CI run: [40183628895](https://github.com/createwithnk/ai-social-manager/actions/runs/40183628895), on main HEAD. Both `validate` and `native-beta` jobs completed successfully. This verifies the tested source as of 25 October, not any uncommitted/local changes or live hosted behavior.
- The CI workflow runs review-manifest, lint, TypeScript checks, build, Node/SQL/Deno tests, Playwright and synthetic native PostgreSQL acceptance. It has no deployment, publishing, credentials or billing steps.
- Branch comparison: `fix/beta-readiness-20261019` is one commit behind main; `development` is 18 commits behind main. Do not resume work on either branch without first comparing it to main.
- The main source contains the three Velo asset Edge Function directories, but this is not proof they are deployed.

## Hosted state checked

### Supabase

- Project `nkfecpdegcmsapvbviky` reports `ACTIVE_HEALTHY`, PostgreSQL 17.6.
- Six deployed Edge Functions were listed: `generate-content`, `social-account`, `social-callback`, `payment-checkout`, `payment-webhook`, and `publish-worker`.
- The three source functions `velo-asset-account`, `velo-asset-callback`, and `velo-canva-catalog` were not present in the deployed-function list.
- A database migration-list request timed out. A security-advisor request returned a project-hibernation response. Therefore current migration inventory and current advisor findings are **unverified**; do not infer them from old reports.
- No SQL writes, function deployments, secrets reads, or configuration changes were performed.

### Vercel

- Project/deployment lookup for `velo-workspace` is blocked by team-scope authorization (403) for team `team_gtUzR27sR7VIDArna1FURz9Y`.
- Deployment status, production domain, environment variables and actual response headers remain **unverified**.
- No authorization link was requested or deployment action attempted.

## Product reality

The merged Velo tools are preparation modules, not live integrations:

- Google Drive: bookmarks/metadata groundwork; Google Picker selected-file onboarding and real media import remain pending.
- Canva: manual CSV export and OAuth groundwork; automatic Autofill/export jobs remain pending.
- Social publishing: preview-only plans for Instagram, TikTok, YouTube Shorts, Snapchat and Google Business Profile; no live posting from these previews.
- WhatsApp: sample/rules-based shadow mode and signature helper groundwork; no production webhook, durable inbox, or live messaging.
- The existing AI generator is deployed as Edge Function version 4, but repository documentation says the newer Beta runtime is not deployed. Real hosted Gemini acceptance is still pending.
- The product should first ship as a controlled text-draft/review/calendar Beta. Do not make multi-platform autopublishing a launch prerequisite for this first milestone.

## Release blockers

1. Obtain an authorized, AasiFlowAI-scoped hosted backup inventory and actual isolated recovery evidence, including relevant Auth/Storage dependencies and object bytes. Synthetic PostgreSQL CI restore is not a hosted backup.
2. Reconcile the exact hosted migration catalog/history and review existing-user impact. Three proposed Beta changes (scheduling guard, owner monitoring, private Beta safety) remain separately gated. Do not run blanket `db push`, replay historical migrations, or apply proposal files without separate approval.
3. Select and approve the exact frontend/generator candidate, Vercel project/team scope, origin, Auth redirects and CORS. Then test hosted JWT/RLS/session revocation, generator, quota and error redaction.
4. Establish verified provider spend/no-charge boundaries before real AI provider tests. Do not infer provider billing caps from database quota logic.
5. Complete human Arabic/native-language, screen-reader and mobile acceptance; decide invited cohort, support, privacy, retention and incident response.
6. Only after the above, add one live provider integration at a time. Start with the existing Instagram contract; keep other platforms and WhatsApp separately gated.

## Recommended execution order

1. **Reconcile source:** use main HEAD above as the baseline; compare the stale development branches and preserve all checkpoints.
2. **Recoverability gate:** obtain authorized backup evidence and rehearse restoration in an isolated destination. Stop if evidence is unavailable.
3. **Hosted compatibility gate:** read-only catalog/history and exact migration hash review; separately request approval for each exact SQL/configuration step.
4. **Private text Beta:** approve one exact frontend/runtime release and a small invite-only cohort; verify two-user isolation, approval invalidation, calendar behavior, quotas, mobile and Arabic.
5. **Asset integrations:** Google Picker/selected-file import first, then Canva Autofill/export, each with provider consent, token rotation/revocation, tenant isolation and media versioning.
6. **Publishing:** one platform at a time with official API approval, exact-content approval binding, queue leases, idempotency and ambiguous-outcome reconciliation.
7. **WhatsApp:** only after durable webhook verification, tenant mapping, deduplication, consent/opt-out, human takeover and owner-routing tests.
8. **Commercial launch:** subscription/credits only after cost measurement, privacy/support readiness and a separately approved billing release.

## Safety boundaries

- Scope is only `createwithnk/ai-social-manager` and Supabase project `nkfecpdegcmsapvbviky`.
- DarulIlm and all other projects must remain untouched.
- Keep publishing and billing disabled.
- No production deployment, SQL/Auth/identity change, provider API call, invitation, social post, WhatsApp message, paid upgrade or customer-data deletion is authorized by this audit.
- Never put credentials, tokens, service-role keys or private provider secrets in chat, Git, browser storage or Vite variables.

## Actions performed for this audit

Read-only GitHub repository/branch/PR/CI inspection; read-only Supabase project and deployed-function inventory; read-only Vercel project lookup. The only failed checks were the Supabase migration/advisor reads (timeout/hibernation response) and Vercel team-scope access (403). No live system was modified.
