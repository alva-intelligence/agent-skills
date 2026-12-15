---
name: frndos-showcase-seed
description: Stand up a client showcase on frndOS staging — new workspace, brand, Brand IQ, subscription, invites, and dummy data on every pillar with competitors — by extending the seeders.
---

# frndOS showcase seed

Build a client-ready demo on **staging**: a workspace, a brand, a subscription, and believable dummy
data on every pillar, with named competitors. It is done by **extending the existing seed
commands with a profile**, never by writing a new seeder. Worked examples: Frisian Flag Indonesia
(FMCG, English copy) and Sekolah Rakyat in Narasvara (government programme, Indonesian copy).

**Before you start, read** [`references/commands.md`](references/commands.md) (every command and its
guards), [`references/new-workspace.md`](references/new-workspace.md) (a client with nothing on
staging yet), [`references/profile-files.md`](references/profile-files.md) (which files a new profile
touches), and [`references/pitfalls.md`](references/pitfalls.md) (failures already hit, with fixes).

## Ground rules (do not trade these away)

- **Local and staging only.** Every path must refuse production: the profile goes in
  `RadarShowcaseProfile::NOT_IN_PRODUCTION`, the data-service profile sets `STAGING_ONLY = True`.
- **Touch only the target brand.** Every seed is allowlisted and writes rows it can find again by a
  marker; re-runs replace only those rows. Never delete what the seed did not write.
- **Dry run before every staging write.** Read the plan: brand id, workspace, host, row counts.
- **No regressions.** The frndGlow cast, every earlier showcase profile and the Telkomsel Radar
  profiles must behave exactly as before. Prove it (see Verify).
- **Publish never sends.** Demo connections are `source = fivetran`, so Zernio has no channel to post
  to. Check `SocialPostService::channels($brand)` returns 0.
- **Images are paid by the Alva treg team (`alva-2`), never a personal account.** Every generation
  call runs with `--org alva-2`; check `treg org ls` shows you in it before spending. Not a member?
  Ask an Alva treg admin to invite you (`treg org invite`); do not fall back to your own team.
- **Credentials:** never write them to a file or a command line. Pipe them over stdin into an
  environment variable for one command. If a user pastes one into chat, use it and tell them to rotate it.
- **The frndOS workflow still applies** (scope → implementation → delivery checkpoints, branch
  `feature/vc-<slug>`, PRs to `develop` / `development`). Staging gets code only via the normal
  "Promote develop → staging"; it is not your merge.

## Phase 1 — Scope (ask once, decide the rest)

Ask the user only for what you cannot decide:

| Ask | Why |
|---|---|
| Workspace and brand name (does it exist on staging yet?) | The seed needs ids; creation is Phase 2 |
| If new: the owner's registered staging email, and teammates to invite (optional) | Phase 2 creates them with that owner |
| Pillars to demo (Insight, Radar, Publish, Research) | Publish and Research are extra steps |
| Competitors, and **why** those competitors | The "why" becomes the story the data tells |
| Copy language | Every text pool is written in it |
| Real vs fictional facts about real entities | If real: cite real outlets and links; social authors stay fictional; never invent a quote from a real person |
| Publish and Research depth | Defaults below |

Decide yourself: industry (a `MarketIndustryKey` slug), images (generated, one prompt per item,
no logos), counts (defaults: 20 Publish posts at mixed statuses, 3 studies, 3 personas).
For "real" facts, run a dated news search and keep the URLs; they become Radar stories and
Research evidence.

## Phase 2 — Workspace, brand, subscription, team (staging)

**New client (nothing exists yet):** ask only for **the email of a registered staging account**; that
person becomes the workspace owner. Then follow [`references/new-workspace.md`](references/new-workspace.md):

1. check the account exists (if not, they register first; never create users);
2. create the workspace with `CreateWorkspaceAction` (owner role, credits, onboarding trial);
3. subscription with `SubscriptionService::changePlanByAdmin` (comped, one cycle);
4. create the brand as the owner with `BrandProvisioningService`;
5. set up Brand IQ: the profile's `dna` + `brandbook` steps for a showcase, or the website smart-creation flow for a real brand;
6. optionally invite teammates with `WorkspaceInviteService` (sends email: confirm the list first).

**Workspace already exists** (the team made it in the UI): skip to step 3 with an existing member as
the acting user. `BrandProvisioningService` refuses government workspaces; check first.

Always use the app's own services, never raw inserts, so roles, permissions, credits and logs match
what the UI would have produced.

## Phase 3 — Build the profile (code)

Follow [`references/profile-files.md`](references/profile-files.md). In short, one profile key
(`<profile>`, e.g. `sekolah_rakyat`) across:

1. **data-service** `profiles/<profile>.py` — the marts (owned, paid, earned, ATL, campaigns, KPIs, AI summaries).
2. **api Insight profile** `database/seeders/demo-brand/<profile>.php` (+ `.signals.php`, `.extras.php`).
3. **Competitor cast** `CompetitorDemoCast::<Case>` with its own id tag + `<Name>CompetitorCast` class.
4. **Radar profile** across `RadarShowcaseProfile`, Listening, Discovery, Market, StoryTexts, Roll, `media.php`.
5. **Publish + Research** data in `.extras.php` (`publish`, `research` keys); the steps already exist.
6. **Images** — one prompt per file in `scripts/<slug>-showcase/prompts.json`, generated with the copied
   generator through the Alva treg team (`TREG_ORG=alva-2`, see commands.md). Commit them under
   `public/`; the api serves them, so no shared bucket is written.

Keep campaigns, pillars and the account handle in lockstep between the data-service and api
profiles. Generalise any "only Frisian Flag" branch you meet instead of adding a second special case.

## Phase 4 — Verify locally, end to end

Run the same order as staging (Phase 5) against local Postgres + local ClickHouse, with a local copy
of the brand. Then:

```bash
php scripts/demo-showcase-check-guard.php            # production refusal, cast id namespaces
php scripts/demo-showcase-check-tabs.php <brand> "<a campaign name>" --with-publish-research
php scripts/radar-showcase/check.php                 # Radar's own invariants
# regression: frndGlow competitor plan identical to the base branch
php artisan demo-day:seed-competitor --dry-run > after.txt   # compare with the same on develop
# idempotency: run --step=publish --step=research twice; counts must not grow
```

Every check passing is the bar. A check that fails for an unrelated brand (e.g. a stale daily roll)
is reported, not hidden.

## Phase 5 — Staging run (after merge and promotion)

Order matters; each later step reads the earlier one. Full commands in
[`references/commands.md`](references/commands.md).

1. **ClickHouse marts** (data-service) — needs a ClickHouse user that can write; the serving user is refused.
2. **`demo-brand:seed`** — all steps except `listening` (Social Listening is Radar's), including `publish`, `research`, then `labels`, `playbook`.
3. **`demo-day:seed-competitor --cast=<profile>`** — needs the competitor ClickHouse databases visible to the user it runs as.
4. **Staging `.env`** (back it up first): `RADAR_SHOWCASE_TARGETS`, `COMPETITOR_ALLOWLIST_BRAND_IDS`, `COMPETITOR_OWN_WEBSITES`; then `config:cache`.
5. **`radar:showcase --brand=<id>`** plan, then `--apply --confirm=<ID>`; later days `--skip-base`.
6. Re-run the three check scripts **on staging**.

## Phase 6 — Report and hand off

Tell the user: what each pillar shows (counts, the story in numbers), proof of no regression, the
safety facts (production refused, nothing sent), every setting you changed with its backup, and
what keeps the demo alive: the daily Radar roll until `RadarShowcaseRoll::LAST_DAY`
(`RADAR_SHOWCASE_DAILY=true` schedules it), the subscription end date, re-running `publish` before a
demo so Scheduled posts are in the future, and credentials to rotate.
