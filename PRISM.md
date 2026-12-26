# Prism notes

Prism uses this fork on branch `prism`. The upstream README stays as the Jetstreamer project README.

## Patches on `prism`

Two commits sit ahead of jetstreamer `main`:

1. Optional transaction `block_time` on firehose transactions.
2. Empty block rewards. Prism does not need rewards, and skipping reward decode keeps the build smaller.

No further Prism patches are planned.

## How Prism uses this repo

[solana-backfiller-plugin](https://github.com/prism-api/solana-backfiller-plugin) depends on branch `prism`, not `main`. Sequential replay is the intended backfill mode.

Engineering docs live in [core/docs](https://github.com/prism-api/core/tree/main/docs).
