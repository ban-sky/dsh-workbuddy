# Changelog

## 0.12.2 — 2026-12-26

- **Windows build fix.** `scripts/build.mjs` runs npm's CLI (`npm_execpath`)
  through the current Node process instead of spawning `npm.cmd`, which Node
  refuses to spawn without a shell on Windows (`EINVAL`).

## 0.12.1 — 2026-12-26

- **CI fix for Windows and the packed-file check.** The `defaultUsagePath` test
  now uses `path.join()` so Windows backslashes match; the CI tar listing is
  written to a file before `grep -q`, avoiding `SIGPIPE` on Linux under
  `pipefail`.

## 0.12.0 — 2026-12-26

- **DSH 0.3.0-rc.5 support.** `engines.dsh` now covers the 0.3.0 release
  candidates (`>=0.2.1-rc.5 <0.4.0-0`), and the `@deepseek-ai/dsh-llm` /
  `@deepseek-ai/dsh-llm-pi-ai` peer ranges accept `0.3.0-rc.5`. Dev dependencies
  moved to `cordis 4.2.1`, `schemastery 3.20.1` and the rc.5 LLM packages so CI
  tests the adapter against the new runtime.
- **macOS and Windows host support.** `chmodSync` calls on the token store and
  device salt are best-effort (Windows has no POSIX modes); the usage page keeps
  the macOS title-bar clearance only when the sidebar is a drawer and the window
  is not fullscreen; the build script derives the `.sha256` file name with
  `basename()` instead of splitting on `/`; platform-specific mode assertions in
  the tests are skipped on Windows.
- CI now runs on Ubuntu, macOS and Windows (Node 24) and checks the packed file
  list with `shell: bash`.

## 0.11.1 — 2026-11-25

- **Fixed the panel rendering blank when signed in.** The check-in card passed its
  body as a single element while `Card` spread `children` into the body div, so
  every signed-in render threw `Spread syntax requires ...iterable[Symbol.iterator]`
  and React unmounted the whole page. Card bodies now go through an `asChildren`
  helper that accepts one node, an array, or `null`.
- **Fixed a second crash path in the benefit rows.** A benefit payload without
  `endTime` made the row call `.slice` on `undefined`; the expiry line now checks
  the field is a non-empty string first.
- **Added client rendering regression tests** (`test/client.test.js`, 3 tests, 159
  total). They stub the module loader, React hooks, and the settings route, then
  render the signed-in panel and assert all five cards, the check-in streak, the
  redeem button, and a signed-out shell. A syntax check cannot catch a render-time
  spread; this can.

## 0.11.0 — 2026-11-25

- **Daily check-in.** A new card tracks WorkBuddy's 「连续登录」 streak: how many
  days in a row, whether today already counted, the next tier, make-up cards,
  and the three redeemable tiers (7 / 14 / 28 days). A day counts only after a
  conversation completes — there is no check-in request to send — so the card
  stays honest about that instead of showing a fake "sign in" button.
  New `lib/growth.js` wraps `GET activity/growth/streak`,
  `GET activity/growth/heatmap`, and `POST activity/growth/redeem`, with the
  `growth` and `redeemGrowth` route actions. Redeeming re-reads the tier first
  and rejects a locked or already-redeemed tier locally, so a stale panel can
  never spend a chance; each write carries a one-shot `client_token` UUID.
  Dates are resolved in the activity's own timezone (Asia/Shanghai), because a
  viewer's local midnight would otherwise shift "today" by a day.
- **DSH Go support.** The plugin now also renders inside the DSH Go phone app:
  a WorkBuddy panel (account, credits, local usage, streak) plus a composer
  status pill. `lib/dsh-go.js` builds the app's declarative v2 view document
  and its data object; `package.json` declares the `dshGo` contributions. The
  host half registers through `ctx.inject(['dshGo'])`, so hosts without the
  bridge keep working untouched.
- **DSH 0.2.2 compatibility.** Peers widened to `^0.2.1-rc.5`, `engines.dsh`
  declares `>=0.2.1-rc.5 <0.3.0-0`, and the pi-ai profile now supplies
  `maxRequestImages` and `imageOffloadCountQuantum` (0.2.2 validates the
  latter against the former; 0.2.1 ignores both).
- 156 tests (was 132): 13 for the growth client, 8 for the DSH Go view, 3 for
  the new route actions.

## 0.10.0 — 2026-11-23

- **Claimable welfare credits.** The accounts card now lists the two official
  give-aways — the new-user gift and the compensation grant — with their credit
  amount, window, and state, and a **Claim** button while an activity is
  running and unclaimed. `active` alone is not enough (a claimed activity keeps
  reporting it), and the status is re-read immediately before writing so a
  stale panel cannot fire a second claim; enterprise accounts get no button at
  all. New `lib/benefits.js` wraps
  `/billing/meter/{check-gift-claimed,claim-gift,compensation-status,claim-compensation}`,
  plus the `benefits` and `claimBenefit` route actions.
- **Rate-limit backoff instead of retrying.** An upstream HTTP 429 now pauses
  *only the throttled account* (60 s, or its `retry-after`, capped at 15 min)
  through a new `RequestPacer.coolDown`, because retrying into a limit is what
  turns a throttle into a risk-control flag.
- **Pacing jitter.** Request starts keep the 1.2 s minimum gap but add 0–400 ms
  of random jitter, so a run of calls never forms a perfectly periodic train
  (`PACING_JITTER_MS`).
- **A request id on every attempt.** Each upstream call, including the 401
  refresh retry, carries a fresh `x-request-id`, so a retry can never be
  mistaken for a duplicate submit.
- **Usage history no longer reads as a column of addresses.** The panel now
  strips the conversation address marker (`<acp …>m00123</acp>`) from the
  *current* user turn before forwarding — earlier turns keep theirs, because
  those are what the model cites. WorkBuddy's usage page lists a request by the
  text of its last user message, so this is what turned every row into
  `<acp …>`.
- 132 tests (was 116): 10 for the welfare client, 3 for the new route actions,
  3 for the shim hardening. `npm run verify` and `scripts/build.mjs` now cover
  `lib/benefits.js`.

## 0.9.3 — 2026-11-11

- **The usage card can no longer be silently empty.** When the settings route
  answers `UNKNOWN_ACTION` (a Host half older than the panel) the card now says
  the statistics module is not loaded yet instead of rendering six zeros, and an
  empty card offers a **Send a self-test** button instead of only a sentence.
- **The self-test proves the whole chain.** `usageProbe` sends one 1-token
  streaming completion through the plugin's own loopback shim — the same path a
  real conversation takes — so the reply exercises shim tap → ledger → settings
  route. It costs 0 credits (single output token) and returns the counters it
  just produced.
- **The ledger is shared safely.** `UsageLedger` gained `reload()`: it re-reads
  the file when another instance (the shim records, the route reads) has written
  it, so the panel can no longer show a stale snapshot. Unflushed local counters
  still win, so a pending write is never clobbered.
- **`usage`/`resetUsage` fall back to the on-disk ledger** when the Host module
  that records completions was not reloaded with the route, so counters already
  on disk stay visible.
- Only requests that go through this plugin are counted — other providers never
  reach the ledger, which is stated in the card hint.

## 0.9.2 — 2026-11-10

- **Fixed the dark-mode text that was nearly invisible.** The panel referenced
  eight design tokens that the theme never defines —
  `--dsw-alias-label-success/-warning/-danger`, `--dsw-alias-bg-success/-warning/-danger`,
  `--dsw-alias-button-primary-label` and `--dsw-font-mono`. Because a missing
  custom property invalidates the whole declaration, every one of those rules
  silently fell back to a hardcoded light-mode hex (`#17663a`, `#8a5a00`,
  `#b42318`, `#fff`), so the signed-in badge, warning chips, error banners and
  danger buttons stayed dark green / dark red on a dark surface.
  They now use the real theme tokens — `--dsw-alias-state-success-primary`,
  `--dsw-alias-state-warn-primary`, `--dsw-alias-state-error-primary` — mixed
  with `--dsw-alias-label-primary` for text, so contrast follows the theme.
- **No hardcoded colours remain in the panel CSS.** All light-mode hex fallbacks
  on the semantic state tokens are gone; the only literals left are the token
  fallbacks themselves. An audit (`var(--dsw-*)` used in the panel CSS vs every
  token the theme defines) now reports zero undefined tokens.
- **Text on coloured fills is now a tint, not white type.** Solid chips used to
  hardcode white on whatever colour upstream sent, and several of those
  (amber `#f59e0b`, green `#22c55e`) only reach ~2.2:1 with white. Chips now pass
  the colour through `--wb-chip-c` and render a 16% wash with 62%-mixed text, so
  any upstream colour reads on both themes. The account avatar and the 「当前」
  chip follow the same rule. Brand fills that genuinely invert (the primary
  button and the login link) keep `--dsw-alias-label-primary-foreground` over
  `--dsw-alias-button-primary-fill`, which flip with the theme.
- **Cards sit on the theme's raised surface.** `.wb-card` and the sticky table
  header use `--dsw-alias-bg-layer-1` instead of `--dsw-alias-bg-base` — identical
  white in light mode, `#232324` on `#151517` in dark, so the cards read as
  separate surfaces. The page also inherits `--dsw-font-family` rather than the
  browser default stack.
- Account avatars moved from an inline style to `.wb-avatar` /
  `.wb-avatar-active`: inactive accounts get a tinted surface with secondary
  text, the active one a brand wash.

## 0.9.1 — 2026-11-10

- **Opening the panel feels instant.** The page fades in over 160 ms and the card
  grid rises with a 20/60/100/140 ms stagger, so the four cards land in order
  instead of popping in at once. `prefers-reduced-motion` disables all of it.
- **Skeletons instead of bare text.** Accounts, connection, and models now draw
  shimmering placeholder rows until their first payload arrives, so opening the
  panel never flashes "Loading" or an empty table.
- **Card surfaces react.** Cards lift slightly on hover (border + soft shadow),
  headers carry a faint tinted band, account rows and usage tiles highlight on
  hover, table rows highlight, and buttons nudge 0.5px when pressed.
- **Header polish.** A hairline rule under the page title separates the heading
  from the grid, and the monogram sits in a slightly larger inset-ringed tile.
- **One-click refresh now covers everything.** The header refresh button also
  reloads the usage card; previously it refreshed accounts, catalog, and credits.
- Tests: 112 total, unchanged (presentation only).

## 0.9.0 — 2026-11-10

- **New Usage card.** A fourth card under the model table reports the tokens this
  machine has spent through the plugin: input, output, cache-hit, and uncached
  token counts, the request count, and credits spent, then tokens per credit,
  credits per 1K tokens, and the cache hit rate, plus a per-model breakdown.
  The card is fixed open and full width; its header carries **Refresh usage** and
  a two-click **Reset**.
- **Real billing numbers, not estimates.** The loopback shim now taps its own SSE
  stream (and the JSON body for non-streaming calls) and records the `usage` block
  WorkBuddy returns: `prompt_tokens`, `completion_tokens`, `prompt_cache_hit_tokens`,
  `prompt_cache_miss_tokens`, and `usage.credit`. Because credits come from the
  gateway itself, the totals match server-side billing; a 1-token ping reports 0.
- **New `lib/usage.js`.** A per-account, per-model ledger with counters only —
  no prompts, responses, or identifiers beyond the account id — persisted debounced
  to `$DSH_HOME/.workbuddy-usage.json` (mode 0600, atomic rename, 1 MB cap, 16
  accounts, 64 models). `summarizeCounters` derives the ratio fields and rounds
  credits to six decimals so repeated addition cannot drift.
- **New Host actions** `usage` and `resetUsage`, exposed through `usagePayload`.
  The client stays quiet when a pre-0.9.0 Host answers `UNKNOWN_ACTION`.
- Tests: 112 total (21 new for the ledger and SSE tap, 3 for the shim recording
  path, 3 for the new actions).

## 0.8.0 — 2026-11-10

- **The accounts and connection cards are fixed open.** `Card` gained a `fixed`
  prop: those two cards render their body unconditionally and their header is a
  plain `div` (no chevron, no toggle button), so there is nothing to collapse.
  Only the models card still toggles. The `open` state shrank to `{ models: false }`.
- **Account rows were rebuilt for legibility.** Each account is now a two-tier
  block: an initial avatar plus the account name and the 「当前」 chip on the first
  line, then an 11px muted meta line with the nickname, domain, token expiry date
  and the first 8 characters of the uid (full uid removed), with switch / rename /
  remove on their own left-aligned row at 26px height. The list cap grew from
  236px to 300px because rows are taller.
- **「添加账号」 now scrolls to the sign-in block** inside the connection card
  (`#wb-login` via `scrollIntoView`) instead of trying to expand a card that can
  no longer collapse.
- The CSS class audit is clean: 97 defined classes, 92 used, the remainder all
  conditional (`wb-card-icon-*`, `wb-bar-ok/warn/low`).

## 0.7.0 — 2026-11-10

- **The accounts and connection cards now share a row baseline.** The grid uses
  `align-items: stretch`, each card is a flex column whose body grows to fill the
  row, and the credits block is pinned to the bottom with `margin-top: auto`, so
  the two cards end at the same edge regardless of how many accounts exist. The
  account list is capped at 236px with its own scrollbar so a long list cannot
  stretch the row.
- **The models table is much more compact.** Cell padding dropped from 9px to
  5px, the header is 10.5px uppercase with 7px padding, reasoning and promotion
  chips use a new `wb-chips-sm` 18px variant, the model name and id sit on one
  baseline instead of stacked, and promotion copy is a single ellipsised line
  with the full text in `title`. The table body scrolls at 340px so the card no
  longer runs long.
- **Colour is used where it carries meaning.** Each card header has a tinted
  inline glyph (blue accounts, green connection, amber models); account rows show
  a coloured initial avatar and a tinted background when active; the connection
  state row has a success/warn status dot; credit bars and their numeric counts
  turn amber below 30% and red below 10%.
- The page keeps the 0.6.0 monochrome mark and theme-token palette; every new
  colour is derived with `color-mix` from `--dsw-alias-state-*` tokens so light
  and dark themes stay consistent.

## 0.6.0 — 2026-11-10

- **The icon is monochrome.** `icon.svg`, the rail glyph, and the page mark
  are now a single line-art W drawn with `currentColor` (rounded square outline
  plus a stroke-only W and a solid dot), so the mark inherits the theme instead
  of carrying its own blue→indigo→violet gradient.
- **The page is a card grid.** Cards render in the order **账号 → 连接 → 模型**.
  The accounts card keeps the account list and the credit balance; the
  connection card now holds the status table, the connection test, the storage
  note, and browser sign-in (the separate sign-in card is gone); the models card
  spans the full row with the catalog table.
- **Responsive grid.** `.wb-cards` is a two-column grid on wide viewports and
  collapses to a single column at 860px, so desktops show at most two cards per
  row and phones show one. The models card opts into `grid-column: 1 / -1`.
- **Typography pass.** 22px/30px page title with tighter tracking, 14px/22px
  semibold card titles with count pills, 13px/21px row titles, 12px/19px hints,
  11px table headers, tabular numerals for credits, a 28px metric value, and a
  consistent 8–16px spacing rhythm. Card headers are borderless when collapsed
  and gain a hairline only when open.
- The connection card keeps a 12px section label (`connection → browser sign-in`)
  so the folded-in sign-in block stays legible.

## 0.5.0 — 2026-11-10

- **The panel moved from Settings into the left sidebar.** It now registers a
  main panel (`main` slot, key `workbuddy`) plus a rail entry
  (`sidebar.panellist`, id `workbuddy`, order 11), so the WorkBuddy icon sits
  right above 「更多」 in the icon rail and opens a full page instead of a
  settings section. The `settings.section` registration is gone.
- **The page was redesigned to match the app's own pages.** It reuses the
  built-in page rhythm: a scrolling 960px-max content column, a 20px/28px
  title with the gradient brand mark and a signed-in pill, 16px rounded cards
  with 52px headers, rows separated by 0.5px `--dsw-alias-border-l4` hairlines,
  30px buttons, and an empty-state block. Every color, border, and focus ring
  comes from `--dsw-alias-*` / `--dsw-specific-*` theme tokens, so light and
  dark themes both follow the app; `[data-platform=darwin]` top clearance is
  respected like the built-in pages.
- Credits got a real metric treatment: a 30px tabular total, per-package
  remaining/total bars on the business accent color, and a wrapped meta line,
  replacing the old inline list.
- Model table is now borderless with hairline row rules, sticky column headers
  in the tertiary label color, and chip-style reasoning levels (the default
  level is filled with the accent color).
- The old settings-only entry is removed, so the panel no longer appears under
  Settings → Plugins or Settings → Models.

## 0.4.0 — 2026-11-10

- **The configuration panel moved out of the Plugins page** into a standalone
  settings section: **设置 → 模型 · WorkBuddy** (slot `settings.section`,
  id `models-workbuddy`, order 11, right after the built-in Models section).
  The four groups — accounts, browser sign-in, models and billing, runtime
  status — are collapsible.
- **Multi-account management.** The credential file is now v3
  `{version:3, activeId, accounts:[...]}`; up to 8 accounts, each with its own
  token, refresh token, and account headers. Switching, renaming, and removing
  work from the panel; signing in again adds an account instead of replacing
  the previous one. A v2 single-account file is read as one account, so
  upgrading never logs anybody out.
- **Per-account isolation and pacing.** Each account derives its own
  `x-machine-id`/`x-session-id` from a local 64-hex device salt, and outbound
  requests are paced per account (1.2 s minimum gap, at most 2 in flight), so
  one account never delays another and identities never mix.
- **Credit balance.** The accounts group shows the active account's total
  credits, a remaining/total bar per package, cycle end dates, and the nearest
  expiry, read from WorkBuddy's billing endpoint (`get-user-resource` for
  personal accounts, `get-enterprise-user-usage` for enterprise ones). A failed
  read reports the error instead of showing zero.
- New `lib/accounts.js` and `lib/credits.js`; 85 tests.

## 0.3.0 — 2026-11-10

- Reads WorkBuddy's app-channel model catalog after sign-in (54 chat models on
  the CN gateway, 23 on the global gateway) instead of only the 20-model
  built-in snapshot; the snapshot remains the signed-out/offline fallback.
- The settings tab gains a **模型与计费** table: reasoning levels (default level
  highlighted), credit multiplier, and active/upcoming promotion windows
  (daily night windows and absolute end dates included). **刷新目录** re-reads
  the catalog and refreshes the DSH model picker in place.
- Adds `lib/catalog-source.js` (per-gateway app-channel UA, media filtering,
  credits normalization) and `lib/promotions.js` (wall-clock windows, IANA
  time zones, cross-midnight ranges).
- New plugin icon and an inline brand mark in the settings header.
- README/README.zh updated; 58 tests.

## 0.2.0 — 2026-11-10

- **Breaking:** browser sign-in is the only credential source. The config
  `token`, `uid`, `enterpriseId`, `domain`, `authFile`, and `writeBack` keys
  and the `WORKBUDDY_TOKEN` / `WORKBUDDY_AUTH_FILE` environment variables are
  removed, together with desktop `*.info` discovery, the paste form, and the
  `save` route action.
- The settings tab now contains only status, browser login, connection test,
  and sign-out. Sign-out deletes `$DSH_HOME/.workbuddy-credentials.json`.
- Configuration is now `baseURL`, `region`, and `port`.
- Security: one 0600 credential file; tokens never enter config, logs,
  responses, or the npm package; `$wbEncrypted` blobs have no input path
  because they are not bearer tokens.
- README and README.zh rewritten for the browser-login-only flow.
- 45 tests.

## 0.1.3 — 2026-11-09

- Rejects a pasted `$wbEncrypted` envelope in the token field with
  `ENCRYPTED_TOKEN` and points at browser sign-in, instead of saving a value that
  can only produce 401.
- Reports `$wbEncrypted` fields in a desktop auth file as encrypted (new
  envelope shape) and refuses to send them as a bearer token.
- 55 tests.

## 0.1.2 — 2026-11-09

- Adds **browser sign-in** to the WorkBuddy settings tab: generate a login link
  for the China (`codebuddy.cn`) or International (`workbuddy.ai`) site, open it,
  and the plugin polls the login state and saves the access/refresh token
  automatically. This works without the desktop app and is the supported path
  when the auth file's tokens are `$wbEncrypted`.
- Decodes JWT claims (`sub`, `enterprise_id`, `tenant_id`, `iss`, `exp`) when the
  account ids are not typed, so a valid pasted bearer token no longer sends empty
  `x-user-id` / `x-enterprise-id` / `x-tenant-id` headers and 401s.
- Token store schema v2 keeps `refreshToken`, `expiresAt`, `tenantId`, and
  `nickname`; a refresh of a saved token writes the rotated values back.
- Encrypted `$wbEncrypted` fields are not bearer tokens; the UI and README now
  say so and point to browser sign-in.
- 54 tests (adds JWT-claim and web-login coverage).

## 0.1.1 — 2026-11-09

- Adds **Settings → Plugins → WorkBuddy**: paste an accessToken (plus optional
  uid / enterpriseId / domain), save and connect without editing YAML, test the
  credential, and clear it again. The token is stored in
  `$DSH_HOME/.workbuddy-credentials.json` with mode `0600` and never returned by
  the Host route.
- Credential precedence: config `token` / `WORKBUDDY_TOKEN` → saved settings
  token → desktop auth file. Clearing the saved token falls back to the file.
- The connection test now sends the smallest possible chat completion, because
  the gateway's `/v3/config` answers without authentication and could not tell a
  valid token from an invalid one.
- 45 tests (token store, settings HTTP actions, probe, saved-token precedence).
- Test connection checks the token typed in the form without saving it, so a
  pasted value can be validated before it is stored.

## 0.1.0 — 2026-11-09

First release.

- Adds a `workbuddy` model provider to DSH: 20 WorkBuddy models (GLM-5.3 family,
  Kimi, MiniMax, DeepSeek-V4, Hy, Step, Space-Bunny) appear in the model picker.
- Reuses a signed-in WorkBuddy / CodeBuddy desktop app: discovers the auth
  document on macOS, Windows, and Linux, reads the bearer token, and refreshes
  an expiring token through `/v2/plugin/auth/token/refresh` (single-flight).
- Runs a loopback OpenAI-compatible shim (127.0.0.1, ephemeral port, random
  per-boot key) that forwards `/v1/chat/completions` and `/v1/models` to the
  WorkBuddy gateway with the account headers the gateway expects.
- Supports manual-token mode (`token` config / `WORKBUDDY_TOKEN`) when the
  desktop file is encrypted or the app is on another machine.
- Maps WorkBuddy errors (401, 402, 429, 404, 5xx) to OpenAI-shaped errors and
  retries once after a token refresh.
- 27 tests: credential discovery/parsing/refresh, shim protocol, PiAiAdapter
  end-to-end (text and native tool calls), and plugin activation.
- GitHub Actions CI (Node 22/24) and a tag-driven release workflow that builds
  the installable tarball on GitHub.
