# AGENTS.md

## What this is

`googlefindmy` — Google FindMy (Find Hub) integration for Home Assistant, as a
**phone-only fork** of [jleinenbach/GoogleFindMy-HA](https://github.com/jleinenbach/GoogleFindMy-HA).
Upstream requires a `shared_key` in `secrets.json`; this fork accepts a bundle
without one, so accounts that own phones and no tracker can be set up at all.

The integration code is upstream's. This fork adds one switch in
`config_flow.py`, drops the release-asset requirement from `hacs.json`, and owns
its own documentation. Everything else is upstream, untouched.

## Layout

- `custom_components/googlefindmy/` — the integration (upstream). `config_flow.py`
  carries the only code change: `ALLOW_MISSING_SHARED_KEY` plus
  `_missing_shared_key_is_acceptable()`, applied at the four import gates.
- `custom_components/googlefindmy/NovaApi/ExecuteAction/LocatePhone/` — upstream's
  phone path: Android ID in `ExecuteActionScope.phone`, action 4 carrying a fresh
  16-byte AES-128-CBC key, location decrypted from the push.
- `custom_components/googlefindmy/Auth/`, `KeyBackup/`, `SpotApi/` — upstream
  authentication, E2EE key handling (trackers only) and Spot API client.
- `hacs.json` — fork-owned: no `zip_release` / `filename`, so HACS installs from
  the repository tree instead of waiting for a release asset.
- `README.md`, `AGENTS.md`, `docs/fork.md`, `docs/internal/fork-sync.md` — owned
  by this fork and restored verbatim on every sync.
- `docs/upstream-readme.md`, `docs/internal/upstream-agents.md` — mirrors of
  upstream's README and AGENTS.md, rewritten on every sync. Never edit them.
- `docs/` otherwise — upstream documentation, as shipped.

## Build & test

There is nothing to build: Home Assistant loads the package from
`custom_components/`. A sync is verified with static checks only.

```powershell
python -c "import ast,pathlib;ast.parse(pathlib.Path('custom_components/googlefindmy/config_flow.py').read_text(encoding='utf-8'));print('ast ok')"
Select-String -Path custom_components/googlefindmy/config_flow.py -Pattern "_missing_shared_key_is_acceptable\(\)" | Measure-Object   # expect 5
git diff --stat upstream/main..HEAD   # expect 8 files: README.md, AGENTS.md, the four docs, config_flow.py, hacs.json
```

The real end-to-end test is Home Assistant itself: import a `secrets.json`
without `shared_key`, add the integration, locate a phone.

## Conventions

- **The gate is the fork.** `ALLOW_MISSING_SHARED_KEY = True` plus the helper, and
  the four call sites must stay in sync. Do not add a second mechanism for the
  same thing; do not make the switch default-on for trackers.
- **Phones need no key; trackers do.** Keep that distinction explicit in code and
  docs: a tracker without `shared_key` must fail at decrypt time with a clear
  message, never block the import.
- **Stay one commit ahead of upstream.** The fork's value is a small, readable
  diff. If a sync needs more than a mechanical replay, stop and reconsider.
- **Never touch `manifest.json`.** The version follows upstream; HACS compares
  versions, and a manual bump only creates conflicts.
- **Secrets:** no `secrets.json`, no tokens, no device identifiers (Android ID,
  IMEI, canonic ID), no coordinates, no host names — this repository is public.

## Documentation (keep it split)

- `README.md` is a landing page: what it is, what it adds, where to install. No
  instructions, no troubleshooting, no protocol details.
- `docs/fork.md` is the user manual: why the gate exists, what works, first
  setup, what to do when something fails.
- `docs/internal/fork-sync.md` is for whoever maintains the fork: layout,
  invariants, sync procedure, pitfalls, rollback.
- Upstream's manual and contributor guide are **mirrored**, not copied by hand:
  `docs/upstream-readme.md` and `docs/internal/upstream-agents.md` are rewritten
  from the upstream revision on every sync, so they never go stale.

## Workflow (required)

After **every** change to the patch or the docs:

1. verify as above (`ast`, five call sites, expected file set),
2. commit with a short imperative message,
3. push to `origin main`,
4. tag the upstream version (`v<version>`) and publish a release only when that
   version changes.

Do not batch unrelated work; do not leave the tree dirty.
