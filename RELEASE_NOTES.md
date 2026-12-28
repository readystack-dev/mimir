# Mimir 3.2.7 — ReadyStack release `3.2.7-CE-ubuntu24.04-r2`

Generated 2026-12-28 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/mimir:3.2.7-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:393f88e93d79647f3783c0c5b7fb7f87cd8f3c55dbde652bb06f0911156d2d9f` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:d6f94cdc0973dfad094af72c6801aa1c19a08fed7131ca9d69d2c1fc930aee73` [`TARGET_DIGEST.txt`].
- **Upstream:** Mimir 3.2.7 built from source at `mimir-3.2.7` of https://github.com/grafana/mimir — upstream notes: https://github.com/grafana/mimir/releases/tag/mimir-3.2.7 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `mimir`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `3.2.7-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (3.2.7); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `github.com/go-jose/go-jose/v4` at least `v4.1.6`: not raised, upstream already pins `v4.1.6` (shipped: `v4.1.6`)
  - `golang.org/x/net` raised from upstream's `v0.62.0` to at least `v0.64.0` (shipped: `v0.64.0`)
  - `github.com/klauspost/compress` at least `v1.20.2`: not raised, upstream already pins `v1.20.2` (shipped: `v1.20.2`)
- Mimir 3.2.7 is unchanged from the release this supersedes (3.2.7-CE-ubuntu24.04-r1); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.14, tar moves from 1.35+dfsg-3ubuntu0.4 to 1.35+dfsg-3ubuntu0.5, golang.org/x/net moves from v0.62.0 to v0.64.0 (raising golang.org/x/crypto from v0.59.0 to v0.60.0), and the Go toolchain moves from 1.26.11 to 1.26.12. Settings, ports and data volumes are those of 3.2.7-CE-ubuntu24.04-r1: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-28)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `mimir` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mimir:3.2.7-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:d6f94cdc0973dfad094af72c6801aa1c19a08fed7131ca9d69d2c1fc930aee73`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 6 of 6 use cases passed (6 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-28).

## Defects fixed

- 21 problems found before release and fixed before it shipped (21 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mimir:3.2.7-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

