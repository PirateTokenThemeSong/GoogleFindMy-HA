# Keeping the fork on upstream

Upstream moves fast (a release every few days, occasionally reworking
`config_flow.py`). This fork is kept as **exactly one commit on top of
`upstream/main`**, rebuilt rather than merged: no rebase, no merge conflicts, no
history to untangle.

## Layout on a sync

| Files | Owner | Handling |
|---|---|---|
| `custom_components/googlefindmy/config_flow.py` | patched | five anchors replayed on the new upstream text |
| `hacs.json` | patched | `zip_release` / `filename` removed |
| `README.md`, `AGENTS.md`, `docs/fork.md`, `docs/internal/fork-sync.md` | fork | restored verbatim from the previous fork commit |
| `docs/upstream-readme.md`, `docs/internal/upstream-agents.md` | mirrored | rewritten from the upstream revision, with a header naming it |
| everything else | upstream | taken as-is |

That is the whole contract: **eight files** differ from upstream, and
`git diff --stat upstream/main..HEAD` must show exactly those eight. The two
mirrors keep upstream's manual and contributor guide readable inside the fork
without maintaining a copy by hand.

## The five anchors

The patch is mechanical, so it is anchored on text that upstream has kept stable:

```python
def _secrets_key_status(parsed: dict[str, Any]) -> tuple[bool, bool]:   # helper goes above
    has_shared, _has_owner = _secrets_key_status(parsed)
    if has_shared:                                    # gate 1: paste
        return False
        if not has_shared:                            # gate 2: options
        if not has_shared:                            # gate 3: discovery
                            if not has_shared:        # gate 4: reauth
```

Each anchor must occur **exactly once** in the upstream file. If a count differs,
upstream restructured the gate: stop, read the new code, adapt the substitution
and record the new anchors here.

## Procedure

1. `git fetch upstream main --tags`, then `git rev-parse upstream/main`.
2. Read `manifest.json` on that revision — the version to tag later.
3. Check the five anchors on `git show upstream/main:custom_components/googlefindmy/config_flow.py`.
4. `git checkout -B main upstream/main`.
5. Restore the four fork-owned files from the previous fork commit.
6. Rewrite the two mirrors from `git show upstream/main:<file>`.
7. Replay the two patched files; assert the helper call appears five times.
8. `git diff --stat` — eight files, nothing else. A large diff means line endings,
   not content.
9. Commit (`Synced onto upstream <version> (<sha>)`), `git push --force-with-lease`.
10. If the version changed: annotated tag `v<version>` plus a release whose body
    is the GitHub changelog link, matching the other repositories' style.

A local script does 1–10 unattended and aborts before publishing if any anchor,
the file set, or the privacy check disagrees. The script is deliberately **not**
in this repository: it holds the local paths and the credentials helper.

## Pitfalls

- **Line endings.** The working copy is CRLF (Windows, `core.autocrlf=true`). Do
  not run `git add -A` with `autocrlf=false`, and do not renormalise the tree:
  the vendored Leaflet files under `custom_components/googlefindmy/vendor/` are
  CRLF on purpose and a renormalise flags ~1300 lines of CSS. Stage the six files
  by name. A diff of tens of thousands of lines is always this.
- **`--amend` after `git checkout -B`** rewrites the upstream merge commit and
  republishes the whole tree as one commit. Always a fresh commit on top.
- **`git add` and the stat cache.** After changing `core.autocrlf`, `git add`
  may reuse stat data and keep old blobs; `git add --renormalize <file>` forces a
  re-read of that file only.
- **Commit signing.** The machine's global config signs commits with an SSH key;
  the fork commits with the GitHub noreply identity and `commit.gpgsign=false`.
- **Privacy.** This repository is public. No host names, no local paths, no
  account or device identifiers, no tokens in code, docs or commit messages.

## Rollback

`git reset --hard <previous fork sha>` then `git push --force-with-lease`. The
previous sha is recorded in the sync history of the maintainer's notes, and every
sync commit is a child of a tagged upstream commit, so it is always recoverable.
