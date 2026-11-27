# Session Handoff — hmdm-stats dashboard work + Octane rebrand

Branch: `claude/local-test-server-stat-features-hkmxk0` (referred to
informally as "stat-features" in commit discussions — same branch, no
separate branch of that exact name exists). Remote: `origin` →
`adnansajjad269/hmdm-server` on GitHub. **No pull request has been opened
for this branch** — per this repo's working agreement, a PR only gets
opened when explicitly asked for, so don't assume one exists.

If you're picking this up cold: read this whole file before touching
anything. It explains *why* things ended up the way they did, not just what
the diff says — several design choices here were only reached after a false
start that looked reasonable on paper.

## Goal

This repo carries Headwind MDM (the open-source Android MDM core, now
user-facing-rebranded to "Octane MDM" — see below) plus an independent
add-on bundle, `hmdm-stats`, that is **not** a modification of Headwind's own
schema or code. It's a separate pipeline: a cron job samples each device's
battery/online status into its own `device_status_history` table, and a
provisioned Grafana instance (LAN-only) renders a fleet dashboard from it,
iframed into a native "Analytics" tab in the web panel. See
`HMDM-STATS-README.md` at the repo root for the full architecture diagram
and install instructions — this handoff doesn't repeat that, only the
decisions and state on top of it.

The work on this branch, roughly in order:
1. Built out the Grafana fleet dashboard: a "Utilization" column on the
   Needs-attention table, then Device/Group/Team filters across all three
   main panels.
2. Replaced a flaky Grafana-alerting-based "offline devices" report with a
   standalone cron script, then added a second webhook split by device
   number prefix.
3. Rebranded all user-visible "Headwind" text (product name, footer vendor
   link, license-header comments) to "Octane".

## Current state

### Done and verified

Commit log on this branch (newest first), with what each one actually did
and why — read this before re-deriving any of it from scratch:

- `62976d0` — Added a second webhook (`ALERT_WEBHOOK_URL_2`) split by
  device-number prefix (`DEVICE_PREFIX_WEBHOOK_2`, default `LMWH2`). Devices
  matching the prefix get their own copy of both the Grafana pipeline-stale
  alert and the offline-devices report; everything else stays on the
  original webhook, unchanged.
- `195d57a` — **Reworked** Group/Team dashboard filter "All" handling (third
  attempt, this one correct — see "Key decisions" #3 below for the full
  story of why the first two attempts failed).
- `f3d71e3` — Renamed the "ITAM Team" picker label to just "Team".
- `a29fb21` — First attempted fix for the Group/Team "All" filter (turned
  out incomplete — superseded by `195d57a`).
- `ee09499` — Added Group and Team filters to all 3 fleet dashboard panels
  (Needs-attention table, Battery-over-time chart, Online/offline
  timeline) — first attempt, had a bug fixed by the two commits above.
- `92d14db` — Scoped the "Needs attention" table by the existing Device
  picker (it wasn't filtered by device before this).
- `e125a3e` — **Not authored by an AI session** — the repo owner uploaded a
  new `logo.png`/`favicon.ico` directly via the GitHub web UI. Don't assume
  these were AI-generated or try to regenerate/redesign them without being
  asked.
- `ea68420` — Footer vendor link/label (`app.vendor.name`/
  `app.vendor.link`) pointed at `octane.store`, changed together so the
  visible text matches where it actually links (not just the href).
- `f0dc329` — License-header comment rebrand: the two literal lines
  `Headwind MDM: Open Source Android MDM Software` and
  `Copyright (C) 2019 Headwind Solutions LLC` → `Octane` equivalents,
  across 382 files, 2 lines changed per file, nothing else touched.
- `b6adbc6` — Front-end display-name rebrand: `app.name` localization key
  (`Headwind MDM` → `Octane MDM`) across all 13 locale files.
- `2d6c1c3` — Utilization column coloring moved from Grafana's declarative
  `fieldConfig.thresholds` into the panel's own SQL (see "Key decisions" #2
  — this was a live bug, not a style preference).
- `3b3e0f2` — Battery-over-time chart: "charging" series color changed from
  bright green to yellow (readability — bright green vs. green was hard to
  tell apart).
- `3da9880` — Utilization column: denominator changed to exclude
  unobserved time before a device's first sample in the selected window
  (previously it silently counted that dead time against the device).
- `f7cccf8` — Added the Utilization column to the Needs-attention table in
  the first place.
- `7edbdc4` — Replaced the Grafana-alerting-based offline-devices report
  with `snapshot/offline_report.py` on its own cron job (see "Key
  decisions" #1 — root-cause bug, not a refactor for its own sake).

Dashboard state as of this handoff: `grafana/provisioning/dashboards/json/
fleet-dashboard.json`, schemaVersion 39, `version: 11`, uid `hmdm-fleet`,
7 panels (Online now / Offline now / Battery-below-X% / Offline->Xh stat
tiles, Needs-attention table, Battery-over-time chart, Online/offline
timeline), 6 template variables: `device`, `group`, `itam_team` (labeled
just "Team" in the UI), `offline_hours`, `low_batt`, `min_utilization`.

Every SQL/dashboard change on this branch was verified against a disposable
local Postgres instance with synthetic fixture data before pushing — see
"Verification method" below. That's the reason this branch has so many
small, individually-tested commits rather than one big one.

### Half-finished / explicitly not done

- **`managedConfig` duplicate-row bug** — fully diagnosed (root cause, file
  references, fix recommendation all given to the repo owner in
  conversation) but the owner said **"Park this for now. I'll revert back
  on this."** Nothing was implemented. See "Known bugs" #1 — do not start
  this fix without being asked again.
- `favicon.ico` (the one uploaded via GitHub UI in `e125a3e`) is a single
  16×16 icon; the original it replaced had 9 sizes up to 256×256. Not
  fixed, not currently blocking anything — would only matter if the icon
  is ever used somewhere larger (bookmarks bar, PWA/home-screen icon).
- Two pieces of cleanup were *suggested* to the repo owner earlier in this
  body of work but never confirmed done: rotating the Google Chat webhook
  credential that was pasted in plaintext during debugging, and removing a
  leftover `ALERT_EMAIL_TO=you@example.com` placeholder from a prior `.env`
  state. Worth asking about if webhook/email alerting ever misbehaves.
- The original 4 Utilization-column design questions (how to handle a
  device's leading data gap, whether gaps carry forward the prior state,
  how strict the "15 minutes ago" lookback should be, and threshold
  color direction/cutoff) are **not** open — they were all answered
  explicitly by the repo owner and are already baked into the current SQL
  and thresholds (commits `3da9880`, `2d6c1c3`). Don't re-litigate them from
  a blank slate; if something about Utilization looks wrong, read those two
  commit messages first.

## Key decisions and why

1. **Standalone cron script instead of a Grafana alert rule, for the
   offline-devices report.** Root cause: Grafana's alert-rule `interval`
   (how often the query re-runs) and Alertmanager's `repeat_interval` (a
   separate clock that just re-sends the *last* notification for a
   still-firing alert, without re-querying) drift out of phase when both
   are set to the same period — a repeat-interval resend can deliver stale,
   pre-recovery data moments before the next real evaluation would have
   caught a device coming back online. A plain cron job that queries fresh
   data on every run has no such state to drift. Full writeup is in
   `snapshot/offline_report.py`'s own module docstring — read that rather
   than re-deriving it.

2. **Utilization column coloring lives in SQL, not in Grafana's
   `fieldConfig.thresholds`.** First implementation put a `${min_utilization}`
   dashboard-variable reference directly in a panel's threshold config,
   assuming Grafana would re-interpolate it live. It doesn't — Grafana only
   re-interpolates dashboard variables inside *query text*, not inside
   `fieldConfig` values. This was only discovered because the repo owner
   reported "changing the threshold isn't updating the coloring" after a
   real deploy. Fixed by moving the `>= threshold` comparison into the
   panel's own SQL and driving the color from the query result instead.
   **Lesson for future dashboard work: never put a bare `${var}` inside
   `fieldConfig`/`thresholds`/`mappings` JSON and expect it to be live —
   only query text (`rawSql`, `$__timeFilter`, etc.) is guaranteed to
   re-interpolate.**

3. **Group/Team "All" filter uses a synthetic `(no group)`/`(no team)`
   option, not a custom Grafana `allValue`.** This took three attempts:
   - *Attempt 1* (`ee09499`): a custom `allValue: "__ALL__"` per variable,
     with a SQL check `'${group}' = '__ALL__'`. Broke immediately — Grafana
     auto-quotes every variable reference (even the bare, unformatted one)
     the same way the explicit `:sqlstring` format does, so the manual
     quotes in `'${group}'` collided with Grafana's own, producing
     something like `''__ALL__''` — two empty strings with a bare
     `__ALL__` token squeezed between them, which Postgres parsed as a
     column reference (`column "__all__" does not exist`).
   - *Attempt 2* (`a29fb21`): switched to `'__ALL__' IN (${group:sqlstring})`
     (membership test instead of equality, so it isn't broken by
     multi-value comma-joining). This fixed the SQL error, but the "All"
     selection still didn't actually filter anything — because this
     Grafana version doesn't honor a *custom* `allValue` the way the design
     assumed at all. Confirmed by inspecting the actual request URL
     Grafana sent, which showed its own reserved token `$__all`, not the
     configured `__ALL__` sentinel.
   - *Attempt 3* (`195d57a`, the one that's live now): dropped the custom
     `allValue` entirely (back to `null`, matching the pre-existing
     `$device` variable, which was always known to work correctly). Each
     variable's own query gained a synthetic `(no group)` / `(no team)`
     option (`SELECT name FROM groups UNION ALL SELECT '(no group)' ORDER BY 1`),
     and panels match devices via a plain
     `COALESCE(g.name, '(no group)') IN (${group:sqlstring})`. When "All"
     is selected, Grafana enumerates every option including the synthetic
     one, so every device matches something — no "is this All" detection
     needed at all, and ungrouped/unassigned devices are correctly included
     by default and can also be explicitly isolated by picking just the
     synthetic option.
   - **Lesson: don't assume a Grafana "custom allValue + sentinel
     detection" design will work without testing it live first — this
     Grafana version doesn't support it the way it's commonly documented
     elsewhere.** The `$device` variable's original plain-`IN`-list pattern
     is the one proven to work; replicate *that* pattern for any future
     filter, not the sentinel approach.

4. **License-header rebrand was scoped strictly to two literal lines.**
   `Headwind MDM: Open Source Android MDM Software` and
   `Copyright (C) 2019 Headwind Solutions LLC` were changed to `Octane`
   equivalents across every file carrying that exact header (382 files,
   confirmed by grep — verified afterward that every touched file had
   exactly one occurrence of each line, no stray double-matches). **Left
   deliberately untouched**, because they're outside what was asked for or
   are internal/non-user-visible: Swagger/API doc strings and
   `@ApiModelProperty` descriptions mentioning "Headwind MDM", `pom.xml`
   `<name>`/`<display-name>` tags, code comments describing actual
   product/launcher behavior (e.g. "Headwind MDM launcher build variant"),
   and the `headwind-kiosk` Angular module name (a code identifier, not
   rendered anywhere in the UI). If a "finish the rebrand" request comes
   in later, these are known gaps, not oversights — confirm scope with the
   repo owner before touching them, since changing the Angular module name
   in particular has a large, non-trivial blast radius for zero user-facing
   benefit.

5. **`app.vendor.name` and `app.vendor.link` were changed together.** The
   footer template renders the vendor name as the link's visible text and
   the link as its href — changing only the href while leaving the visible
   text as `h-mdm.com` would have been a mismatched/misleading link.

## Architecture / setup notes

- **Build**: standard Maven reactor (`mvn clean install`, Java 8, produces
  `server/target/launcher.war`) for the Headwind/Octane webapp itself. The
  `hmdm-stats` bundle is a **separate, non-Maven system** living at the repo
  root (`install.sh`, `preflight.sh`, `migrations/`, `snapshot/`,
  `grafana/`, `sql/`, `config/`), installed independently via
  `sudo ./install.sh` (idempotent; flags `--dry-run`,
  `--skip-grafana-install`, `--skip-webpanel`).
- **Deploy pattern used throughout this branch's work**:
  - Webapp/Java changes: `cd ~/hmdm-server-src && sudo git pull origin
    <branch> && ~/deploy-headwind.sh` (full rebuild + redeploy).
  - Grafana-provisioning-only changes (dashboard JSON, alert rules,
    `install.sh` itself): `cd ~/hmdm-server-src && sudo git pull && sudo
    ./install.sh` — no Java rebuild needed, much faster turnaround.
- **Env vars read from `.env`** by `install.sh` (names only — this file
  intentionally contains no values/secrets):
  - Snapshot/threshold tuning: `SNAPSHOT_INTERVAL_MIN`,
    `ONLINE_THRESHOLD_SECONDS`, `RETENTION_DAYS`, `BATTERY_WARN`,
    `BATTERY_CRIT`, `OFFLINE_ALERT_SECONDS`, `OFFLINE_REPORT_INTERVAL_HOURS`,
    `HMDM_DB_NAME`.
  - Grafana bind/URL: `GRAFANA_BIND_ADDR`, `GRAFANA_URL`,
    `GRAFANA_PUBLIC_URL`.
  - Schema-mapping overrides passed to preflight: `BATTERY_JSON_KEY`,
    `CHARGING_JSON_KEY`.
  - DB role passwords (auto-generated via `openssl` and persisted back into
    `.env` if left empty): `HMDM_STATS_DB_PASSWORD`,
    `HMDM_GRAFANA_RO_PASSWORD`.
  - Alerting: `ALERT_WEBHOOK_URL`, `ALERT_WEBHOOK_URL_2`,
    `DEVICE_PREFIX_WEBHOOK_2` (default `LMWH2`), `ALERT_EMAIL_TO`,
    `SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`.
  - `WEBAPP_DIR` (optional, passed to the webpanel Analytics-tab injector).
  - **Important shell gotcha hit during this work**: `install.sh` sources
    `.env` via `. .env`, which means an **unquoted `&`** in a value (e.g. a
    webhook URL with `?key=...&token=...`) is parsed as the shell
    background operator, silently truncating/losing the rest of the value.
    Always wrap values containing `&` in double quotes in `.env`.
  - A related gotcha: `rebranding`-type values (product name, vendor
    link/name) are cached in a browser cookie with no explicit expiry
    (AngularJS `$cookies.put` default = session cookie). After changing
    `app.name`/`app.vendor.*`, a user's browser may keep showing the old
    value until they close and fully reopen their browser (not just
    reload the tab) — this is expected, self-healing behavior, not a bug.
  - **Known discrepancy, not yet fixed**: `HMDM-STATS-README.md` claims
    secrets live in `.env` "(0600, gitignored)", but `.env` is **not**
    actually listed in this repo's `.gitignore` (verified directly — only
    `server/context.xml`, `server/build.properties`, and similar are). No
    `.env` file is currently tracked or present in this checkout, so
    nothing has leaked yet, but the gitignore gap is real. If you're
    touching `.env` handling for any reason, add `.env`/`*.env` to
    `.gitignore` while you're in there.
- **DB roles created by `install.sh`**:
  - `hmdm_stats` — `SELECT` on `devices`; `SELECT`/`INSERT`/`DELETE` on
    `device_status_history`; conditionally `SELECT` on `plugin_itam_log` if
    that table exists.
  - `grafana_ro` — `SELECT` on `devices`, `device_status_history`,
    `groups`, `deviceGroups`; conditionally `SELECT` on `plugin_itam_log`.
- **File paths `install.sh` writes on the server** (all under standard
  system locations, none secret): `/etc/hmdm-stats/hmdm-stats.conf`,
  `/opt/hmdm-stats` (runtime copy), `/var/log/hmdm-stats/`,
  `/etc/logrotate.d/hmdm-stats`, `/etc/cron.d/hmdm-stats` (snapshot job),
  `/etc/cron.d/hmdm-stats-offline-report` (only present when
  `ALERT_WEBHOOK_URL` is set), `/etc/grafana/grafana.ini` (merged, original
  backed up alongside), `/etc/grafana/provisioning/datasources/
  hmdm-postgres.yaml`, `/etc/grafana/provisioning/dashboards/
  hmdm-stats.yaml`, `/var/lib/grafana/dashboards/hmdm-stats/
  fleet-dashboard.json` (the actual dashboard JSON Grafana loads),
  `/etc/grafana/provisioning/alerting/hmdm-rules.yaml`,
  `/etc/grafana/provisioning/alerting/hmdm-contact-points.yaml`,
  `/etc/grafana/provisioning/alerting/hmdm-notification-policies.yaml`
  (includes prefix-based routing when `ALERT_WEBHOOK_URL_2` is set).
- **Server/device identifiers seen during live debugging on this branch**
  (names only, no credentials): web panel host `mdm-lmwh.duckdns.org`,
  Grafana bind address `10.10.10.12:3000`, dashboard uid `hmdm-fleet`,
  example device-number prefixes `LMWH1` / `LMWH2`, Headwind groups named
  `LMWH1` and `General`. Note that the group `LMWH1` and the device-number
  prefix `LMWH1` sharing a name is this deployment's own naming convention,
  not something the system enforces — don't assume that overlap
  generalizes to other installs or other prefixes.
- **Verification method used for every SQL/dashboard change on this
  branch** (no live Grafana instance is available in this sandbox, so this
  is the only way to test changes before pushing): spin up a disposable
  local Postgres cluster (`pg_ctlcluster <ver> main start`), create a
  throwaway database with the real `device_status_history` / `devices` /
  `groups` / `deviceGroups` / `plugin_itam_log` schema, insert synthetic
  rows covering the specific edge cases in play (e.g. a device with no
  group, a device whose data starts partway through the selected window),
  extract the exact panel `rawSql` string from the dashboard JSON with a
  small Python script, substitute Grafana's macros/variables by hand with
  `sed` (`$__timeFrom()`/`$__timeTo()` → literal timestamps,
  `${var:sqlstring}` → a literal quoted list), and run the resolved SQL
  directly via `psql`. This caught real bugs before deploy every time it
  was used — except once: the Grafana-custom-`allValue` behavior in Key
  decision #3 is a property of Grafana itself, not the SQL, so no amount of
  local Postgres testing could have caught it. That one was only found by
  reading the actual request URL Grafana sent after a live deploy. Keep
  this in mind as the method's one blind spot — when in doubt about
  Grafana-side (not SQL-side) behavior, ask for it to be checked live
  rather than assuming.

## Known bugs and open issues

1. **Parked by explicit request — do not start without being asked again.**
   Two `Application Setting` rows (package `com.freekiosk`, attribute
   `managedConfig`) can exist simultaneously for the same Configuration,
   with different `config_version` values embedded in their JSON, and
   **both** get sent to the device with no server-side "pick the latest"
   logic. Root cause, fully diagnosed:
   - `configurationApplicationSettings` (the DB table backing this feature)
     has only a surrogate `id SERIAL PRIMARY KEY` — no unique constraint on
     `(configuration, package, attribute name)`.
   - The save path (`ConfigurationDAO.updateConfiguration()`) deletes all
     existing rows for the configuration and bulk-reinserts whatever array
     the Angular client submits, with no dedup.
   - The Angular "Add" button (`configurations.controller.js`,
     `addApplicationSetting()`) unconditionally pushes a new array entry
     with no check for an existing row with the same package+attribute.
   - At device-sync time, `SyncResource.combineDeviceLogRules()` only
     dedupes *device-level* overrides against *configuration-level*
     settings (a map keyed by `applicationId+name`, device wins) — it does
     **not** collapse duplicates *within* the configuration-level list
     itself, so the final JSON sent to the device is a plain array
     containing both conflicting objects.
   - Recommended structural fix (not implemented): (a) a new Liquibase
     changeset adding a unique constraint on
     `configurationApplicationSettings(extRefId, applicationID, name)`,
     with a data-cleanup step first (keep the row with max `lastUpdate`);
     same for the device-level equivalent table; (b) update
     `combineDeviceLogRules()` to also collapse the configuration-level
     list by `(applicationId, name)`, keeping the greatest `lastUpdate`,
     before merging with device overrides; (c) add a duplicate check in
     the Angular `addApplicationSetting()` handler.
   - Immediate, no-code-change workaround already given to the repo owner:
     manually delete the stale/older row in the web panel's Application
     Settings tab.
2. `.gitignore` doesn't cover `.env` despite `HMDM-STATS-README.md` saying
   it does — see Architecture notes above.
3. The user-supplied `favicon.ico` (uploaded via GitHub UI, commit
   `e125a3e`) is single-resolution (16×16) versus the original's 9 sizes.
   Cosmetic only, not blocking.

## Next steps, in priority order

1. If the repo owner revisits the `managedConfig` duplicate-row issue,
   implement the structural fix described in "Known bugs" #1 — get
   explicit confirmation of scope first, since it touches DB schema,
   backend merge logic, and frontend UI.
2. If you're touching `.env` handling for any reason, add `.env`/`*.env` to
   `.gitignore` while you're in there.
3. If a proper multi-resolution favicon is ever wanted, it needs a real
   source image from the repo owner — raw image bytes pasted directly into
   a chat message cannot be extracted to disk in this environment; the
   working `logo.png`/`favicon.ico` arrived via a direct GitHub web-UI
   upload instead, which is the pattern to ask for again if a replacement
   is needed.
4. No other known pending work on this branch as of this handoff.
