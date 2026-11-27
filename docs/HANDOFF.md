# Handoff: hmdm-stats (device history, Grafana dashboard, alerting) on Headwind MDM

**Read this before touching anything in this repo.** It covers the `hmdm-stats`
bolt-on bundle layered on top of the Headwind MDM server, built and iterated
across many sessions. The Maven/Java server itself (`common/`, `server/`,
`plugins/*`) is upstream Headwind CE plus local modifications noted below —
`CLAUDE.md` covers that side; this file covers everything added for
`hmdm-stats` and the operational state of the live deployment.

## Goal

The customer (device fleet branded **LMWH**, device numbers like `LMWH1-013`,
`LMWH2-001`) runs Headwind MDM CE to manage ~150-250 Android kiosk devices.
Headwind CE overwrites its `devices` table on every sync and keeps no
history, so there was no way to see battery/online trends over time or get
proactive alerts. `hmdm-stats` is a read-only, additive pipeline that:

- samples battery level, charging state, and online/offline status into its
  own history table,
- serves a Grafana fleet dashboard (stat tiles, a "needs attention" table,
  battery-over-time colored by online/offline, a state timeline),
- surfaces that dashboard inside the Headwind web panel itself as a native
  "Analytics" tab,
- alerts on low battery and a stalled pipeline via Grafana, and reports
  currently-offline devices on a strict schedule via a separate webhook
  mechanism (deliberately **not** a Grafana alert — see Key Decisions).

It must never modify Headwind's own schema or behavior, and must survive
Headwind upgrades/rebuilds.

## Current state

**Working and deployed to production** (the live VM; see Architecture below):

- `device_status_history` table + `snapshot/snapshot.py` cron (every 10 min
  by default) sampling battery/charging/online per device from `devices`.
- Grafana fleet dashboard
  (`grafana/provisioning/dashboards/json/fleet-dashboard.json`), including
  Group and ITAM-Team filters on all 3 panels, a Utilization column on the
  needs-attention table, and device-picker-scoped charts.
- Native "Analytics" tab in the Headwind panel
  (`analytics.controller.js`/`.html`, wired into `app.js`/
  `tabs.controller.js`/`content.html`) — gated on both an `analytics`
  permission (granted to all roles) and `authService.isLoggedIn()`.
- Grafana alert rules: `hmdm-battery-warn`, `hmdm-battery-crit`,
  `hmdm-data-stale` (see `grafana/provisioning/alerting/rules.yaml.tmpl`).
- **Offline-devices report**: a standalone cron script
  (`snapshot/offline_report.py`, NOT a Grafana rule — see Key Decisions)
  that reports currently-offline devices (with a known ITAM owner) in three
  duration tiers, strictly on a fixed interval
  (`OFFLINE_REPORT_INTERVAL_HOURS`, default 4h).
- **Just finished and verified live**: splitting that report (and the
  battery alert routing) across **two webhooks by device-number prefix** —
  `LMWH2*` devices go to a second Google Chat webhook, everything else
  (`LMWH1*` and any unmatched device) stays on the original. Confirmed
  working via the live cron log: `sent primary report: 22 devices offline` /
  `sent secondary report: 2 devices offline`. Commit `62976d0`, currently the
  tip of `stat-features`.
- Headwind panel itself has been rebranded front-end-only to "Octane MDM"
  (license headers, display name, footer link → octane.store) — this is
  cosmetic, not part of hmdm-stats, done in earlier commits on this branch.
- An "ITAM" (IT Asset Management) plugin now exists in the server
  (`plugins/itam` — not written as part of hmdm-stats, but hmdm-stats'
  offline-report query depends on it: it joins `plugin_itam_log` to find
  each device's current owner and **excludes devices with no owner/owner
  "N/A"** from the offline report entirely). If ITAM data is wrong or
  missing for a device, it silently never appears in the offline report —
  not a bug, but a frequent point of confusion.
- Lombok/JDK compatibility fixed (`pom.xml`: `lombok.version` → `1.18.46`,
  `maven-compiler-plugin` → explicit `annotationProcessorPaths`) so the
  server builds cleanly on modern JDKs (verified against JDK 25).

**Known half-finished / drifted:**

- `.env.example` is **not present in this repo** (checked multiple times
  across sessions — it keeps getting lost, possibly never committed after
  being recreated once). The live server's actual `.env` has real values but
  there is no template/reference copy in git. See Next Steps.
- `HMDM-STATS-README.md` is **stale** on the Grafana access model: it still
  says "LAN only, anonymous Viewer access" (lines ~70, ~170, ~275), but the
  real deployment has moved to Grafana behind a public HTTPS reverse proxy
  with anonymous access **disabled** (login required) — see
  `grafana-overrides.ini.tmpl`'s own comments, which are accurate and explain
  why. The README was not updated to match. Needs a pass.
- The reverse proxy itself (nginx or similar, terminating HTTPS and forwarding
  a `/grafana/` path to Grafana's `:3000`, used by `analytics.controller.js`
  for the mixed-content-safe iframe) **is not in this repo at all** — it's
  configured directly on the server, undocumented in version control. Nobody
  picking this up cold can see that config without server access.
- Two JWT-SSO attempts for the Analytics iframe were tried and reverted (see
  Key Decisions) — logging into Grafana inside the iframe is still a manual,
  separate login today. Not broken, just not as smooth as originally wanted.

## Key decisions (and rejected approaches)

1. **Offline-devices report is a plain cron script, not a Grafana alert
   rule.** A tiered "offline > 12h / 1-12h / <1h" report was originally built
   as a Grafana alert rule with a Go notification template, routed through a
   webhook contact point on a 4h `repeat_interval`. It was **fully retired**
   (commit `7edbdc4` and the long chain before it — `a7dc06f` through
   `74be4fd` is the whole saga if you want the history) because Grafana's
   rule `interval` (how often the query re-runs) and Alertmanager's
   `repeat_interval` (a separate clock that just re-sends the *last*
   notification without re-querying) drift out of phase — a repeat-interval
   resend can fire stale, pre-recovery data moments before the real next
   evaluation would have caught a device coming back online. Along the way:
   rounding bugs misbucketed devices right at tier boundaries (fixed by
   switching ROUND→FLOOR, then back to ROUND(...,1) for precision — see
   `2a08b3a`/`74be4fd`), a Go template `join` call failed on a slice type
   mismatch, and Grafana's `disableResolveMessage` was toggled off then
   explicitly reverted on request ("resolved notifications should still be
   sent"). None of that history needs to be redone — the current plain-cron
   design (query fresh, format, send, exit) sidesteps the whole class of bug
   by construction. Do not move this back into Grafana alerting.

2. **Two webhooks split by device-number prefix, not two separate alert
   pipelines.** When asked to replicate alerting to a second webhook for
   `LMWH2*` devices, the fleet-wide `hmdm-data-stale` check (no device
   identity) goes to **both** webhooks (user's explicit choice), while
   per-device alerts/report route by prefix with **unmatched devices
   defaulting to the original webhook** (also an explicit choice — not
   "drop them"). Implemented via a second Grafana contact point +
   notification-policy routes matching `device_number =~ "^<prefix>"` and
   `alertname = "Snapshot pipeline stale"` (the latter with `continue: true`
   to hit both receivers), and a parallel split inside `offline_report.py`.
   Fully backward compatible: leaving `ALERT_WEBHOOK_URL_2` unset reproduces
   the old single-webhook behavior byte-for-byte (verified).

3. **Grafana's file-provisioned alerting resources are intentionally
   GUI-locked.** Contact points/notification policies are generated by
   `install.sh` from `.env` with no `disableProvenance` flag, so Grafana's UI
   shows them read-only (padlock icon, no Edit). This is deliberate — it
   keeps the whole alerting config in git and immune to being silently wiped
   by a reinstall or restart. **Do not set `disableProvenance: true`** to
   make them GUI-editable unless someone has decided that git-as-source-of-
   truth is no longer wanted; it reintroduces exactly the problem file
   provisioning was added to avoid.

4. **Grafana access model changed from LAN-only+anonymous to
   public-proxy+authenticated**, mid-project. Originally Grafana bound only
   to the LAN IP with anonymous Viewer access, explicitly to let the
   Analytics iframe load without a login prompt, with a hard rule "never
   port-forward :3000." That assumption broke once the Headwind panel itself
   became reachable from the public internet (reverse-proxied over HTTPS) —
   anonymous Viewer at that point means anyone on the internet, not just the
   LAN. Anonymous access was disabled, `GRAFANA_PUBLIC_URL`/
   `serve_from_sub_path` were added, and the iframe now goes through a
   same-origin `/grafana/` proxy path on HTTPS panels (direct `:3000` only
   still works on a plain-HTTP panel). See `grafana-overrides.ini.tmpl`'s and
   `analytics.controller.js`'s own comments — they're accurate and detailed.
   **The README was not updated to match this — treat the code comments as
   the source of truth, not `HMDM-STATS-README.md`, until that's fixed.**

5. **JWT SSO for the Analytics iframe: attempted twice, reverted both
   times.** Grafana's `auth.jwt` `url_login` feature silently rejects a
   valid JWT with no session cookie and no logged error — matches open
   upstream Grafana bugs (grafana/grafana#90200, #91464), not something
   fixable on our side. `[auth.jwt] enabled = false` is set explicitly (not
   just omitted) so a stale `enabled = true` from an earlier attempt can't
   linger. Don't retry this without checking if those upstream issues have
   since been fixed in a newer Grafana release.

6. **The open-source Headwind `deviceinfo` plugin was evaluated and
   rejected** as an alternative data source for history (full writeup in
   `HMDM-STATS-README.md`'s "Why not the built-in deviceinfo plugin?"
   section). Short version: its DB schema/settings exist and look tempting,
   but the Android-side code that would populate it
   (`DetailedInfoWorker.schedule()`) is a documented Pro-only stub in the
   launcher — enabling it collects nothing. `hmdm-stats` deliberately reads
   `devices`/`devices.info` instead, which the free launcher already
   populates via its real, unconditional 15-min sync.

## Architecture / setup

**Repo layout** (repo root, not a Maven module):
`install.sh`, `preflight.sh`, `migrations/`, `snapshot/` (`snapshot.py`,
`offline_report.py`, their cron wrappers/cron files), `grafana/`
(`grafana-overrides.ini.tmpl`, `provisioning/{datasources,dashboards,
alerting}/`), `sql/`, `config/`, `webpanel/` (fallback runtime-patch path for
non-source deployments, superseded by the native Analytics tab).

**Install**: `sudo ./install.sh` from wherever the repo is cloned on the
server (idempotent; flags `--dry-run`, `--skip-grafana-install`,
`--skip-webpanel`). It copies itself to `/opt/hmdm-stats` (`RUNTIME`), writes
`/etc/hmdm-stats/hmdm-stats.conf` (mode 600 — DB/webhook credentials), and
installs two cron jobs: `/etc/cron.d/hmdm-stats` (snapshot) and
`/etc/cron.d/hmdm-stats-offline-report`.

**Build the Headwind server itself** (unrelated Maven side):
`mvn clean install -DskipTests` from repo root — see `CLAUDE.md` for the full
module order and WAR output path.

**Env vars read by `install.sh`** (from `.env` next to `install.sh` — **no
`.env.example` exists right now, see Next Steps**; names only, no values):
`HMDM_DB_NAME`, `HMDM_STATS_DB_PASSWORD`, `HMDM_GRAFANA_RO_PASSWORD`,
`SNAPSHOT_INTERVAL_MIN`, `ONLINE_THRESHOLD_SECONDS`, `RETENTION_DAYS`,
`BATTERY_WARN`, `BATTERY_CRIT`, `BATTERY_JSON_KEY`, `CHARGING_JSON_KEY`,
`OFFLINE_ALERT_SECONDS`, `OFFLINE_REPORT_INTERVAL_HOURS`,
`GRAFANA_BIND_ADDR`, `GRAFANA_URL`, `GRAFANA_PUBLIC_URL`, `ALERT_EMAIL_TO`,
`SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`, `ALERT_WEBHOOK_URL`,
`ALERT_WEBHOOK_URL_2`, `DEVICE_PREFIX_WEBHOOK_2` (default `LMWH2`),
`WEBAPP_DIR`.

**Gotcha learned the hard way**: any `.env` value containing an unquoted `&`
(e.g. a webhook URL with `?key=...&token=...`) breaks silently — `install.sh`
sources `.env` as a bash script, and bash treats a bare `&` as "background the
previous command," so the variable ends up empty with no error. **Always
double-quote URL values in `.env`.**

**Live server facts** (confirmed this session — ask the user to reconfirm
anything server-identity-related before relying on it, since the reverse
proxy / public hostname aren't in this repo): Ubuntu VM, Postgres `hmdm`
database, Tomcat 9 serving the WAR at `/var/lib/tomcat9/webapps/ROOT`,
Grafana on `10.10.10.12:3000` (LAN address — may now sit behind a reverse
proxy for public HTTPS access, per Key Decision 4), device fleet numbered
`LMWH1-*`/`LMWH2-*`. Server shell user for hmdm-stats work:
`mdm@mdm-virtual-machine`, repo checked out at `~/hmdm-server-src`.

## Known bugs and open issues

- **`.env.example` missing from git** (see above) — real risk of someone
  recreating `.env` from scratch and missing a variable, or not knowing what
  exists at all.
- **`HMDM-STATS-README.md` describes an outdated Grafana access model**
  (LAN-only/anonymous) that no longer matches the code.
- **Reverse proxy config isn't version-controlled anywhere.**
- `.gitignore` has had `.env` drop in and out of being properly ignored
  across sessions — double check `git status` doesn't show `.env` as
  trackable before any `git add -A`/`git add .` on this repo.
- JWT SSO for the Analytics tab is unsolved (not just unfinished — blocked on
  upstream Grafana bugs).

## Next steps, in priority order

1. **Recreate and commit `.env.example`** documenting every variable in the
   list above (placeholder values, not real secrets), so a fresh clone isn't
   flying blind. Cross-check against the real server's `.env` for anything
   this list missed.
2. **Update `HMDM-STATS-README.md`'s access-model section** to match
   `grafana-overrides.ini.tmpl`/`analytics.controller.js`'s current reality
   (public proxy, authenticated, `/grafana/` same-origin path) — the code
   comments already have the accurate explanation, this is a doc sync, not
   new investigation.
3. **Document the reverse proxy config** somewhere in-repo (even just a
   README section with the vhost/location block) so it's not solely living
   on the server.
4. Verify the Grafana-native `hmdm-battery-warn`/`hmdm-battery-crit` alerts
   actually deliver correctly split across both webhooks on the server (the
   offline-report split was confirmed live; the Grafana-rule routing was
   verified by rendering/parsing the generated YAML locally, but not yet
   triggered against a real battery event on production — worth confirming
   next time a real low-battery device shows up, or forcing one for a test).
5. Revisit JWT SSO for the Analytics iframe if/when upstream Grafana fixes
   grafana/grafana#90200 / #91464.

## Branches / where this lives

Everything above is on **`stat-features`** in `adnansajjad269/hmdm-server`,
currently at commit `62976d0` ("Add a second webhook, split by device number
prefix"). This is the only branch this work has happened on — no open PR,
it's being pushed directly and deployed from this branch on the live server.
