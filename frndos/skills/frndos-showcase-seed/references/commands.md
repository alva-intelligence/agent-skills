# Commands, in run order

Placeholders: `<B>` brand ULID, `<W>` workspace ULID, `<CH_HOST>` the staging ClickHouse host,
`<PG_HOST>` the staging Postgres host, `<API>` the staging api base URL. Find the hosts in the
server's own `.env` files; never copy them into docs or chats.

## 1. ClickHouse marts — data-service

```bash
cd <data-service dir>
ALLOW_REMOTE_SEED=1 .venv/bin/python database/seeders/frnd_agg_marts/demo_day/seed_demo_brand.py \
  --profile=<profile> --brand-id <B> --brand-name "<Brand>" --allow-shared-workspace \
  --image-base <API>/demo-brand/<slug>/ --confirm-host <CH_HOST> --dry-run
# then the same without --dry-run, with CH_USER / CH_PASSWORD of a mart-write user in the env
```

Guards:
- `STAGING_ONLY` profile: any remote host that is not staging is refused **before connecting**.
- `--profile` must be spelled out (`--prof…` is refused); `.env` is read first.
- The serving user (`frndos_data_service`) is refused for writes (`refuse_serving_user`).
- `--allow-shared-workspace` needs `GENERATOR_SCALE = "frndglow"` (brand-scale rows).
- Locally: `APP_ENV=local CH_HOST=127.0.0.1 CH_PORT=8123 CH_SECURE=false`, `--image-base http://localhost:9191/demo-brand/<slug>/`.

Expect: about 8–9k mart rows, 21 KPI targets, 6 AI summaries, 7 ownership rows.

## 2. Insight + Publish + Research — api `demo-brand:seed`

```bash
php artisan demo-brand:seed <B> --profile=<profile> --user=<workspace member email> \
  --step=dna --step=tabs --step=connections --step=campaigns --step=dashboard --step=knowledge \
  --step=brandbook --step=signals --step=kvs --step=decks --step=business \
  --step=publish --step=research --step=labels --step=playbook
```

- Refuses production (raw `APP_ENV`), a brand outside the profile's `workspace_id`, and a brand with
  real (non `demo-`) connections.
- Never run `--step=listening` for a Radar showcase brand.
- `labels` and `playbook` read the marts through data-service: step 1 first.
- `publish` / `research` skip when the profile has no such key.
- Long runs on a server: `nohup … > /tmp/x.log 2>&1 &` and poll the log.

## 3. Competitor tab — api `demo-day:seed-competitor`

```bash
php artisan demo-day:seed-competitor <B> --workspace=<W> --cast=<profile> \
  --confirm-host=<CH_HOST> --confirm-pg-host=<PG_HOST> --dry-run
# then without --dry-run
```

- Needs `ALLOW_REMOTE_SEED=1` on staging.
- The ClickHouse user it runs as (`FRND_OS_MASTER_*`) must see `competitor_intel` and `market_intel`. If the
  api's user cannot, run it once with a writer user, without touching `.env` or the config cache:
  `APP_CONFIG_CACHE=/tmp/nocache.php FRND_OS_MASTER_HOST=… FRND_OS_MASTER_USERNAME=… FRND_OS_MASTER_PASSWORD=… php artisan …`.
- The state file records the cast; another `--cast` is refused (it would delete the wrong rows).
- `--verify` prints the page as the services see it.
- It prints the env lines the page needs (next step).

## 4. Staging `.env` (back up first)

```bash
cp .env /root/api-php.env.bak-<slug>-<date>
```

- `RADAR_SHOWCASE_TARGETS` (JSON object): add
  `"<B>":{"workspace":"<W>","profile":"<profile>","industry":"live|none"}`.
  The Radar plan tells you which: `live` when the industry already has real coverage on staging.
- `COMPETITOR_ALLOWLIST_BRAND_IDS` += `<B>` (comma list).
- `COMPETITOR_OWN_WEBSITES` += `<B>=<own website host>`.
- `COMPETITOR_COLLECT_ENABLED=true` (usually already on).

Edit with a small script that parses the JSON and appends to the lists; check the key set is
unchanged (`diff <(sed 's/=.*//' backup) <(sed 's/=.*//' .env)`), then `php artisan config:cache`, then
read the config back (`RadarShowcaseTargets::entries()` must report no errors).

## 5. Radar — api `radar:showcase`

```bash
php artisan radar:showcase --brand=<B>                                  # plan, writes nothing
php artisan radar:showcase --brand=<B> --apply --confirm=<B upper case> # first apply (base + roll)
php artisan radar:showcase --brand=<B> --apply --confirm=<B upper case> --skip-base   # later days
```

- The plan refuses when scheduled features (radar_ai, listening, signals, competitor) are on, or the
  `industry` declaration is wrong. The first apply turns the switches off; it never edits real rows
  ("foreign rows unchanged").
- Needs the competitor seed first (Radar reads the cast's competitors).
- The roll stops at `RadarShowcaseRoll::LAST_DAY`. `RADAR_SHOWCASE_DAILY=true` schedules the daily
  `--skip-base` run for every target at 00:30 WIB; without it someone must run it every day.
- Never re-run without `--skip-base` after the first apply (the manifest check fails).

## 6. Prove it

```bash
php scripts/radar-showcase/check.php
php scripts/demo-showcase-check-guard.php
php scripts/demo-showcase-check-tabs.php <B> "<campaign name>" --with-publish-research
```

## Brand and subscription (tinker, staging)

```php
$ws = App\Models\Workspace::findOrFail('<W>');                 // type must be 'organization'
App\Support\WorkspaceProfile::isGovernment($ws->id);            // must be false to add a brand
$u = App\Models\User::where('email', '<member>')->firstOrFail();
$u->current_workspace_id = $ws->id; Auth::login($u);
$brand = app(App\Services\Brand\BrandProvisioningService::class)->create($u, '<Brand>', ['website' => 'https://…']);

$plan = App\Models\SubscriptionPlan::where('slug', 'starter')->firstOrFail();
app(App\Services\SubscriptionService::class)->changePlanByAdmin($ws, $plan, $u);   // one comped cycle
```

## Image generation (treg, Alva team)

Every image is generated through **treg under the Alva team, `alva-2`** (display name "Alva"). It
is the team's spend and the team's archive, not a personal account's.

```bash
treg org ls                         # you must be listed in alva-2; if not, ask an Alva treg admin to invite you
treg --org alva-2 balance           # check before spending; ask the user before a large batch
```

Copy `scripts/frisian-flag-showcase/generate-images.sh` to `scripts/<slug>-showcase/` and pin the
team on its treg call: `treg --org "${TREG_ORG:-alva-2}" --json call reapi.image-gen.gpt-image-2-5 …`
(the generator in the frndOS api repo predates this pin and uses the active team; check
`treg org ls` shows `alva-2` as active, or add the flag). Write `prompts.json` (`style`,
`competitor_style`, `images: {path: prompt}`; prefix `@competitor ` for unbranded competitor
scenes). It skips existing files; `--only <substring>` limits; run several `--only` groups in
parallel. GPT Image 2.5, quality low, about USD 0.004 per image (79 images ≈ USD 0.33).
Never use a personal treg team or another image provider for showcase images.
