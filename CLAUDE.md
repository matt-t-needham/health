# health (was health.bix.computer, port 3014)

> **Retired 2026-12-01.** Matt stopped using the Oura ring: it worked, but the
> data was never useful. Don't build on it or redeploy it unless Matt revives
> the project.

What it was: Oura ring data with no Oura app or cloud. An Android app
(`android/`, `docs/android-design.md`) owned the ring over BLE and uploaded raw
events to a host relay (`relay/`, 172.17.0.1:9102), which spooled them for
`health-ingest` (`ingest/`) to commit into `oura.db`. The dashboard was
upstream [open_health](https://github.com/Th0rgal/open_health)'s
`oura dashboard` at the pinned `OPEN_HEALTH_REV`, with `patches/` applied,
behind a `health-proxy` nginx route allowlist and Cloudflare Access.

## Where things are

- **Data:** `~/health/` (`data/oura.db`, `profile.json`, `feature_modes.json`;
  `eval/` two-ring reference nights for `staging-eval/`; `relay/spool/`).
  Kept outside the apps tree so ai-router can't read it.
- **Removed from bix-infra** in "Retire health service" (#12, `ecb4a9a`):
  compose services `health` + `health-proxy`, `nginx/health.conf`, the
  `services.toml` entry. Restore them from that commit's parent.
- **Host:** the `health-relay`/`health-ingest` units are gone, but
  `/etc/systemd/system/health-relay.service.d/` (the Access AUD drop-in) may
  remain; `install-host.sh` recreates everything outside the apps tree.
  Cloudflare route and Access app were retired.

## Reviving it

- **Ring key:** the HTPC copy was deleted; the phone's Keystore held the only
  one. If that's gone, the ring needs a factory reset (needs a bonded,
  authenticated device, or the open_oura dock procedure) and a new key.
  Never set the ring up in the Oura app after a reset: it installs Oura's key.
- **One bond only:** a provisioned ring cuts off any unbonded central within
  2-3 connection events (Android GATT 133). Moving it means a factory reset.
  A second "Oura Ring 4" in the house is someone else's; pairing must check
  the serial.
- **Never put a ring key in `~/health/data`:** `oura dashboard` auto-loads
  `oura*.key` beside the database.
- **Proxy is an allowlist.** Routes like `/api/ring-key` (key export) must stay
  closed; `patches/dashboard-trim.patch` removes their controls. Recheck routes
  and patches whenever `OPEN_HEALTH_REV` is bumped (`patches/README.md`).
- The dashboard 403s any Host but `127.0.0.1:<port>`, hence
  `network_mode: service:health-proxy`; recreating `health-proxy` strands
  `health` (`up -d --force-recreate health` after).
- `HEALTH_RELAY_ALLOW` must match the `health` network's subnet, or uploads
  fail closed with 403. Relay needs both the Access JWT and the device bearer.
- Samsung needs the app on "Unrestricted" battery; a 3-hourly watchdog alarm
  exists because a killed WorkManager run once stopped syncs for 42 h.
- Scores need Oura's proprietary models, which we don't have; raw metrics only.
  Upstream CI is macOS-only; the Linux build is ours.

## Commands

```bash
# Dashboard image
cd ~/apps/bix-infra && docker compose build health && docker compose up -d health
# health-ingest binary
cd ~/apps/health && docker build --target ingest -t health-ingest-build .
cid=$(docker create health-ingest-build) && docker cp $cid:/src/health-ingest/target/release/health-ingest bin/health-ingest && docker rm $cid
# Relay tests
cd relay && python3 -m pytest -q
# Provision the phone (from the Mac; -T matters or the script refuses)
ssh -T matt@192.168.0.47 '~/apps/health/relay/provision-phone.sh' \
  | adb shell "run-as computer.bix.health sh -c 'cat > files/provision.json'"
```

Phone app build/install: `android/README.md`.
