# Provenance — Mimir (`3.2.7-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/grafana/mimir
- Revision built: `mimir-3.2.7` (commit `8ee7c07863ad0692dea3cc149d2a0d2279e5a330`)
- Source tree: `4ff4b9b5271611b366e5c3be6dd22eec76c0ec68485970143689094481f18896` over 15564 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796840631` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/mimir:3.2.7-CE-ubuntu24.04-r2` — index digest `sha256:393f88e93d79647f3783c0c5b7fb7f87cd8f3c55dbde652bb06f0911156d2d9f` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:d6f94cdc0973dfad094af72c6801aa1c19a08fed7131ca9d69d2c1fc930aee73` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mimir:3.2.7-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 30 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 8, pins in the kit's dockerfiles 8, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-mimir-3.2.7-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-mimir-3.2.7-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/mimir/trail/3.2.7-CE-ubuntu24.04-r2.

