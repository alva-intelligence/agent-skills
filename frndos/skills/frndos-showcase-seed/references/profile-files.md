# Files a new showcase profile touches

`<profile>` is the snake_case key (e.g. `sekolah_rakyat`), `<slug>` the kebab-case image dir
(`sekolah-rakyat`), `<tag>` a short id namespace (`sr-`). Copy the nearest existing profile
(`frisian_flag`, `sekolah_rakyat`) and rewrite every string; do not template.

## data-service

| File | What |
|---|---|
| `database/seeders/frnd_agg_marts/demo_day/profiles/<profile>.py` | `WORKSPACE_ID`, `STAGING_ONLY = True`, `GENERATOR_SCALE = "frndglow"`, 4 `THEMES` (captions, hashtags, comments), `CAMPAIGNS`, `RELATED_CAMPAIGNS`, `PILLARS`, `KOLS`, `ACCOUNT_HANDLE`, `SERVICES`, `AI_SUMMARIES`, `IMAGE_BASE`, `theme_of()` |
| `database/seeders/frnd_agg_marts/demo_day/README.md` | one row for the profile |
| `docs/OUTSTANDING.md` | one entry for the human-run staging step (mart-write user, never the serving user) |

`seed_demo_brand.py` needs no change for a new profile.

## api — Insight, Publish, Research

| File | What |
|---|---|
| `database/seeders/demo-brand/<profile>.php` | `workspace_id`, `brand`, `account.handle`, `images` (= `<slug>`), `dna`, `tabs`, `campaigns`, `labels`, `dashboards`, `knowledge`; requires the two below |
| `database/seeders/demo-brand/<profile>.signals.php` | signal setup + 5–7 trends |
| `database/seeders/demo-brand/<profile>.extras.php` | `kvs`, `decks`, `business`, `playbook`, `publish`, `research` |

`publish` rows: `post, day (relative to run date), channel, format, pillar, objective, status, image, caption`.
- `format` must be one of `PublishPlanColumns::FORMAT_OPTIONS` (`Feed post, Carousel, Reel, Story, Video, Short, Text only`).
- `objective` must be one of the brand's own **Objective label options** (the `labels` step creates them), not the generic list.
- `pillar` must be one of the profile's Content Pillar options.
- `status` is a team status name (`To do, Crafting, Needs review, Approved, Scheduled, Published, Dropped`).

`research.studies[]`: `name, brief, decision, method (StudyMethod), engine (StudyEngine), days_ago,
summary, findings[{headline, confidence, evidence[{url, quote, source}]}], sources[{url,title,kind}]`,
optional `synthetic: true`. `research.personas[]` must match the web type: `demographics {age,
occupation, education, location, relationship_status, income_level}`, `psychographics {confidence,
values[], personality[]}`, `opportunity {confidence, description}`, `behaviors {confidence,
media_use[], brand_behavior[]}`, plus `segment, name, tagline, image, members`.

## api — Competitor cast

| File | What |
|---|---|
| `app/Enums/CompetitorDemoCast.php` | new case + its `tag()` (`<tag>`) |
| `app/Services/Competitor/Demo/<Name>CompetitorCast.php` | `data()` with **the same keys** as `FrisianFlagCompetitorCast` (accounts, competitors, own_website, weights, products, captions, tags, thumbs, brands, outlets, news/launch/press, plan, campaigns, campaign_messages, `and`, dek, body, topics, bodies, platform_weights …) |
| `CompetitorDemoCatalog::cast()` | add the case to the exhaustive `match` |
| `CompetitorDemoVerifier::detailLines()` | add the case: [competitor to detail, competitor with a follower gap] |
| `DemoDaySeedCompetitorCommand` `--cast` help text | mention it |

Check key parity: `array_diff(array_keys(A::data()), array_keys(B::data()))` must be empty both ways.

## api — Radar

| File | What |
|---|---|
| `app/Enums/RadarShowcaseProfile.php` | new case in `VALUES` and `NOT_IN_PRODUCTION` |
| `app/Support/Demo/RadarShowcaseListening.php` | `PROFILE_TOPIC_SPECS['<profile>']` (keys `harga, sinyal, tagihan, promo` are fixed; rename by `name`), its category labels, `PROFILE_CONTEXT['<profile>']` (authors, voices, spike, incidents, outlook) |
| `app/Support/Demo/RadarShowcaseDiscovery.php` | `PROFILE_<X>` const, `PROFILES`, `PROFILE_COPY` (hashtags, actors, pattern, sentiment, evidence, events, prediction, volume), the bound-profile `match` |
| `app/Support/Demo/RadarShowcaseMarket.php` | `ARM_<X>`, `ARM_LABELS`, `CAST_COMPETITORS` (short key ⇒ competitor name, must equal the cast), `industryFor()`, the arm `match`es (stories, trends, note, why, preferred topic), `<x>Stories()` and `<x>Trends()` |
| `app/Support/Demo/RadarShowcaseStoryTexts.php` | one entry per story slug |
| `app/Support/Demo/RadarShowcaseRoll.php` | text pools + the topic-name `match` that picks them |
| `resources/demo-radar/media.php` | `story.<profile>.<slug>` and `trend.<profile>.<Str::slug(trend name)>` entries |

## api — images, checks, docs

- `public/demo-brand/<slug>/` (Insight, Publish, Research, competitor thumbs) and
  `public/radar-fixtures/<profile>-story-*` / `-trend-*` (Radar). File names must match what the
  profiles and casts reference; verify every referenced file has a prompt and exists.
- `scripts/<slug>-showcase/{generate-images.sh,prompts.json}`.
- `scripts/demo-showcase-check-guard.php` covers every `NOT_IN_PRODUCTION` profile automatically; add
  the new cast's name list and tag.
- `docs/<slug>-showcase-runbook.md`, PRD and track per the frndOS workflow.
