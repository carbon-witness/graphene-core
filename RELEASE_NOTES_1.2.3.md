# graphene-core 1.2.3 (in development)

**Branch:** `release/1.2.3-dev` ([carbon-witness/graphene-core](https://github.com/carbon-witness/graphene-core/tree/release/1.2.3-dev))
**Previous version:** 1.2.2 — tag `graphene-1.2.2` (November 29, 2026), [release notes](RELEASE_NOTES_1.2.2.md)

Builds of this branch call themselves `1.2.3-carbon-<commit>` (`witness_node --version`, the user agent peers see);
the Windows GUI shows such a peer as "1.2.3 carbon-build". The docker workflow pushes the branch to
`ghcr.io/carbon-witness/graphene-core:release-1.2.3-dev` for test nodes.

## Summary

graphene-core 1.2.3 is a fix release for P2P sync:

- **A late copy of a sync block no longer disconnects the peer that sent it.** A node syncing from several peers lost
  its slowest peer over and over, which on a network with one distant good seed meant syncing without it.

Consensus rules, block format, P2P messages and the chain database are unchanged.

## Fixes

### A late copy of a sync block no longer disconnects the peer

**What happened.** During sync the node asks its peers for blocks and pushes them as they come. Another peer can
deliver a block first; the copy from the peer the block was asked from then arrives when the head has moved on. The
fork database keeps only the blocks above the last irreversible one (`head - LIB + 1`, about 15 blocks on mainnet),
so pushing the late copy failed:

```
attempting to push a block that is too old        (fork_database.cpp, _push_block)
```

`send_sync_block_to_node_delegate` (libraries/net/node.cpp) takes any exception but `block_older_than_undo_history`
for an invalid block, so the node disconnected the peer that sent the copy:

```
Failed to push sync block 36163790 (id:0227d0ce…): client rejected sync block sent by peer: … too old
disconnecting client 139.28.170.7:1776 because it offered us the rejected block
```

and the peer saw `You offered us a block that we reject as invalid`. The reconnect that followed was rejected as a
second connection while the first one was still closing (`I rejected your connection request (hello message)`).

It hit a slow peer the most. Found on a Windows node on an office network, 235 ms from the Hong Kong seed: syncing at
about 3000 blocks per second from several peers, the node got block 36163790 from Hong Kong when its head was already
near 36170000, and lost that seed within seconds of every start. The network itself was not at fault: TLS 1.3 to the
seed on its P2P ports and 188 KB over one TLS connection to its API went through.

**The fix** is in `application_impl::handle_block` (libraries/app/application.cpp), before the block is pushed:

- a block at or below our head whose id is the one in our chain is skipped: `handle_block` returns `false`, as for a
  block that changes nothing, and the peer stays connected;
- a block at or below our head on another branch, at or below the last irreversible block, throws
  `block_older_than_undo_history` — a fork we cannot switch to. This was the TODO next to `push_block`. During sync the
  P2P code answers it by no longer fetching sync blocks from that peer (`inhibiting fetching sync blocks from peer …`)
  and keeps the peer connected, so the peer can still sync from us.

A block on another branch above the last irreversible block goes to `push_block` as before and can switch forks. After
sync (normal operation) a peer that offers a block from a fork below the last irreversible block is still
disconnected, as before; only the message is different.

## Testing

- CI on `487d0e8a`: tests (`app_test`, `cli_test`, fc `any_ip_test`), docker and windows builds — green.
- The Windows build `graphene-node-win64-1.2.3-487d0e8a` on the office network where the disconnects were found:
  about 2500 blocks per second, the Hong Kong seed stayed connected, no `too old`, `reject as invalid` or `inhibiting`
  in the P2P log. With 1.2.2 the seed was lost within seconds.
- There is no automated test of the case: it needs two P2P nodes and one of them delivering a block late.

## Compatibility

- No protocol changes in consensus, no hardforks; the chain database format is unchanged.
- P2P messages are unchanged; 1.2.3 works with 1.2.2 and older nodes. Old nodes still disconnect a peer that sends them
  a late copy of a sync block; the fix helps the node that runs it.

## Commits

Since 1.2.2 (the `graphene` branch), in order; the commit that last updated this list is not in it.

**graphene-core**
- [`208065b9`](https://github.com/carbon-witness/graphene-core/commit/208065b96a27404adbfb45630fdce721d772c62c) build: version 1.2.3 on the release/1.2.3-dev branch
- [`487d0e8a`](https://github.com/carbon-witness/graphene-core/commit/487d0e8a632c7d5ada867a1cd3c1f4e4f26ca27f) app: a late copy of a block we already have does not disconnect the peer
