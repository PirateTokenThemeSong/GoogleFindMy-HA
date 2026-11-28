# Fork guide

This fork targets one situation: **the Google account owns Android phones and no
Find Hub tracker.** Everything below is about that case. For anything else, read
the [upstream manual](https://github.com/jleinenbach/GoogleFindMy-HA#readme).

## Why the key is missing

Home Assistant's import requires `shared_key`, the account-wide key used to
decrypt tracker reports. Google keeps it in the `finder_hw` security domain,
which is created when a **tracker is paired**. Two consequences:

- The unlock page (`accounts.google.com/encryption/unlock/android?kdi=…`) answers
  `closeView` instead of `setVaultSharedKeys`, so there is no key to fetch.
- `GetEidInfoForE2eeDevices` answers HTTP 200 with an empty body, so the owner
  key cannot be derived either.

Phones do not use either key. They are listed without a canonical ID, are
addressed by their Android ID, and answer a locate request with a location
encrypted under a fresh 16-byte AES-128-CBC key that travels in that request. A
bundle without `shared_key` is therefore enough to track them — which is what
this fork allows.

## What the fork changes

| File | Change |
|---|---|
| `custom_components/googlefindmy/config_flow.py` | `ALLOW_MISSING_SHARED_KEY = True` and `_missing_shared_key_is_acceptable()`, used at the four import gates (paste, options, reauth, watched-file discovery) |
| `hacs.json` | `zip_release` / `filename` removed, so HACS installs from the repository tree |

Tracker decryption keeps its behaviour: it needs `shared_key`, and it now reports
that at decrypt time instead of stopping the whole import. Set
`ALLOW_MISSING_SHARED_KEY = False` in `config_flow.py` to restore the upstream
rule.

## First setup

1. HACS → ⋮ → *Custom repositories* → `https://github.com/PirateTokenThemeSong/GoogleFindMy-HA`,
   category **Integration** → *Download*.
2. Restart Home Assistant.
3. Settings → Devices & services → *Add integration* → **Google Find My Device**.
4. Paste the full contents of `Auth/secrets.json`, generated with the upstream
   tooling (bundled CLI or the Docker login helper — see the upstream manual).

Do not restart in the middle of the flow: the bundle is validated, written to the
config entry and the cache in one go.

## Generating `secrets.json`

Upstream's own tooling, unchanged. Two options:

- **Bundled CLI** — copy `custom_components/googlefindmy/` into an empty
  directory and run `python main.py` there; it writes `Auth/secrets.json`.
- **Docker login helper** — `custom_components/googlefindmy/docker-login/`, runs
  Chrome inside a container with a pinned version.

Then open `Auth/secrets.json` and paste the whole file. A bundle from a
phone-only account holds `aas_token`, `fcm_credentials` and `username`, and no
`shared_key` — that is expected here.

## When something fails

- **`keys_missing` on import** — the integration installed is not this fork, or
  `ALLOW_MISSING_SHARED_KEY` is `False`. Check the file actually contains
  `_missing_shared_key_is_acceptable`.
- **Device list is empty** — the account has no devices on the Find My Device
  network, or the bundle belongs to another account. Re-run the login.
- **A phone never answers a locate** — it must be on. The request is a push: an
  offline phone simply returns nothing, with no error.
- **Trackers show no locations** — expected without `shared_key`. Pair a tracker
  once and the key exists; after that, re-run the login and use upstream.
- **A phone asks for confirmation** — action 4 shows a notification on the phone
  in some builds. That is Google's behaviour, not the fork's.

## Security model

The bundle carries an `aas_token`, which mints API tokens without the password
or 2FA. Treat `secrets.json` as a password, never commit it, and delete the copy
once the integration is set up. This repository contains no credentials.
