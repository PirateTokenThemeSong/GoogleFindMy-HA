<p align="center">
  <img src="custom_components/googlefindmy/brand/icon.png" width="104" alt="Google FindMy">
</p>

<h1 align="center">Google FindMy · phone-only fork</h1>

<p align="center">Find Hub devices in Home Assistant, for accounts that own phones and no tracker.</p>

A fork of [jleinenbach/GoogleFindMy-HA](https://github.com/jleinenbach/GoogleFindMy-HA).
Upstream refuses every `secrets.json` that has no `shared_key` (`keys_missing`),
and Google only creates that key once a Find Hub tracker has been paired. This
fork lets such a bundle through, so the phones listed for that account — which
need no `shared_key` at all — can be tracked.

## What it does

- **Phones** — location, battery level and Wi-Fi name, addressed by Android ID
  with a fresh per-request AES-128-CBC key. Nothing else is needed.
- **No `shared_key` gate** — a bundle without the key imports instead of failing
  at the first step.
- **Trackers unchanged** — they still need the key; decryption says so at
  runtime instead of blocking the whole setup.
- **HACS from the tree** — no release asset required, installs straight from
  `main`.
- **One commit on upstream** — kept in sync weekly; the diff stays a handful of
  files.

## Get started

HACS → ⋮ → *Custom repositories* → this URL, category **Integration** →
*Download* → restart Home Assistant → add the integration and paste the contents
of `Auth/secrets.json`.

→ [Fork guide](docs/fork.md)

## Documentation

- [Fork guide](docs/fork.md) — what changes, what still needs keys, first setup,
  what to do when it refuses a bundle
- [Sync & release](docs/internal/fork-sync.md) — how this fork tracks upstream
- [Upstream manual](docs/upstream-readme.md) — the full documentation, mirrored
  from upstream on every sync (source:
  [jleinenbach/GoogleFindMy-HA](https://github.com/jleinenbach/GoogleFindMy-HA#readme))

## Status

Tracks upstream **1.15.43**. Phones only: without a paired tracker the account
has no `finder_hw` security domain, so `shared_key` cannot be obtained from
Google at all — that is exactly why the gate is relaxed here.
