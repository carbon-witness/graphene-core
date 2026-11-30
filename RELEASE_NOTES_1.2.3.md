# graphene-core 1.2.3 (in development)

**Branch:** `release/1.2.3-dev` ([carbon-witness/graphene-core](https://github.com/carbon-witness/graphene-core/tree/release/1.2.3-dev))
**Previous version:** 1.2.2 — tag `graphene-1.2.2` (November 29, 2026), [release notes](RELEASE_NOTES_1.2.2.md)

Builds of this branch call themselves `1.2.3-carbon-<commit>`.

## Fixes

- **A late copy of a sync block no longer disconnects the peer that sent it.** During sync another peer can deliver
  a block first; the copy from the peer the block was asked from then arrives when it is already older than the
  fork database keeps, and pushing it failed with "attempting to push a block that is too old". The P2P code took
  that for an invalid block and disconnected the peer, with "You offered us a block that we reject as invalid" on
  its side. It hit a slow peer the most: a node on a network with 235 ms to its seed lost that seed over and over
  while syncing. Now a block that is already in our chain is skipped, and a block on another branch at or below the
  last irreversible block is reported as a fork we cannot switch to, after which the node stops fetching sync blocks
  from that peer but stays connected to it.
