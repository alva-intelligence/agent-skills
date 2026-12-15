# New workspace from scratch (staging)

Use this when the client's workspace and brand do not exist yet. The user gives you **one thing: the
email of a staging account** that becomes the workspace owner. Everything else runs through the
app's own code, so roles, permissions, credits, trial and logs come out exactly as if the owner had
clicked through the UI. Never insert rows by hand.

Run each block in `php artisan tinker` inside the staging api directory. Ask once before Step 5
(it sends real email); the rest needs no extra approval beyond the scope the user gave.

## Step 0 — Check the owner exists

```php
$owner = App\Models\User::where('email', '<owner email>')->first();   // must not be null
```

Not found → stop. Ask the person to register on staging first. Do not create users.

## Step 1 — Create the workspace (owner = that user)

```php
$ws = app(App\Actions\Workspace\CreateWorkspaceAction::class)->execute($owner, '<Workspace name>', true);
```

What the action does, so you can report it:
- creates the organization and an `organization` workspace with a unique slug;
- attaches the user with the **owner** role and the owner's workspace permissions;
- creates the credit rows (0/0);
- switches the owner's **current workspace** to the new one (tell them: their next login lands there);
- starts the 14-day onboarding trial (or waits for setup, behind `trial-start-at-lanyard`).

A workspace with the same name already existing is fine (slugs are unique); check first with
`App\Models\Workspace::where('name', 'ilike', '%<name>%')->get()` and ask if one looks like theirs.

## Step 2 — Subscription (if the demo needs one)

```php
$plan = App\Models\SubscriptionPlan::where('slug', 'starter')->firstOrFail();   // starter, team, pro, …
app(App\Services\SubscriptionService::class)->changePlanByAdmin($ws, $plan, $owner);
```

Cancels the onboarding trial and activates the plan for one billing cycle, comped (no charge,
`auto_renew = false`, expires at `end_date`). Report the end date.

## Step 3 — Create the brand (as the owner)

```php
$owner->current_workspace_id = $ws->id; Auth::login($owner);
App\Support\WorkspaceProfile::isGovernment($ws->id);   // must be false; government workspaces cannot add brands
$brand = app(App\Services\Brand\BrandProvisioningService::class)
    ->create($owner, '<Brand name>', ['website' => 'https://<brand site>']);
```

Gives the brand its default label attributes and every workspace admin access to it.

## Step 4 — Set up Brand IQ

Pick one; do not mix them on the same brand.

**A. Showcase (default):** the profile fills Brand IQ. Run `demo-brand:seed <brand> --profile=<profile>`
with `--step=dna` (DNA, tonality, industry, competitors, visual rules) and `--step=brandbook`
(Brand Book deck), as part of the full seed in commands.md. Use this whenever the brand gets dummy data.

**B. Real brand from its website:** the product's own path, best done by the owner in the UI
(Brands → New brand → website). The chain is `POST /brands/smart-creation` (ai-service reads the
site, saves one pull for 24 h) → `POST /brands` with `website_pull_id` → `BrandWebsiteSeeder` starts
one Brand IQ import. It needs the `brand-website-seed` switch, a plan or a workspace still in setup,
and a brand with no Brand IQ sources yet. For a brand that already exists, use the Brand IQ setup
screen instead.

## Step 5 — Invite teammates (optional, sends email)

Ask the user for the emails and a role (`admin` sees every brand automatically; `member` needs brand
access granted). Then, as the owner:

```php
$invites = app(App\Services\WorkspaceInviteService::class);
foreach (['<email 1>', '<email 2>'] as $email) {
    $invites->createOrRefresh(workspace: $ws, email: $email, roleSlug: 'admin',
        customPermissionsJson: null, inviterName: $owner->name, inviterEmail: $owner->email, inviter: $owner);
}
```

- Each person gets the invite mail and joins on accept; nothing is attached before they accept.
- `null` means an invite already pending for that email: report it, do not loop.
- The workspace Members screen does the same thing and lets the owner pick brand access per person;
  prefer it when the user wants fine-grained access.

## Step 6 — Continue

You now have the workspace id and brand id. Put them in the profile (`workspace_id`, data-service
`WORKSPACE_ID`) and continue with Phase 3 of SKILL.md. Report back: workspace id and slug, brand id
and slug, the owner, the plan and its end date, and the invites sent.
