---
title: Chain summaries and content TTL
description: How Eld replaces old blocks with a chain summary once every live post’s TTL has passed that height.
---

# Chain summaries and content TTL

Most chains keep every block on disk for as long as the chain exists. Eld does not. A post names how many blocks it stays live. While any post from a height is still inside that window, nodes keep the raw blocks that committed it. Once every post that was created at or before a height has expired, those blocks are replaced by one **chain summary**: a small header plus a compressed snapshot of application state. Later nodes can keep agreeing on balances, stake, namespaces, and validator sets without replaying the deleted blocks.

The summary is a commitment to application state at a height called the **frontier**. Deleted block bodies stay deleted.

## What the frontier is

Every full node keeps an in-memory set of posts that have not expired. Each entry is the block where the post was committed, the block where it expires, and the message id.

At the end of every block the application:

1. Adds posts committed in that block.
2. Drops every post whose expiry height is less than or equal to the current height.
3. Looks at what is left. The frontier becomes one less than the **oldest commit height** still in the set. If nothing is left, the frontier becomes the current height.

The frontier only moves forward. It is stored in application state and covered by `app_hash`, so every validator computes the same value.

A post created at height 40 that expires at height 80 holds the frontier at 39 until that post expires, even if older posts have already expired. Heights at and below the frontier no longer contain a live post, so they are safe to stop storing as raw blocks.

```text
heights:  1 ........ 39 | 40 ........ 80 | 81 ........ tip
          summarized   | post still live | raw blocks kept
          frontier=39  | created at 40    |
```

The Tendermint node is told about the frontier only on a block whose height is a multiple of `blocks_per_epoch` (20 blocks in the local-dev parameter set; the live value comes from genesis). On that block, `EndBlock` returns the current frontier in `updated_frontier`. A value of `0` means the node should not move its local frontier. Between those blocks the application still advances the stored frontier; the consensus node just waits for the epoch boundary before it builds a new summary.

## What a summary contains

There is one summary on disk, under the block-store keys `SH:` (header) and `SB:` (body). A newer summary replaces the previous pair.

**Header** (`SummaryHeader`). This is the record other nodes can check without the snapshot bytes:

| Field               | Meaning                                                                                                               |
| ------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `end_height`        | The frontier this summary covers                                                                                      |
| `summary_hash`      | Hash of the header protobuf with this field left empty, so the digest covers every other field, including `body_hash` |
| `body_hash`         | Hash of the compressed snapshot bytes                                                                                 |
| `app_hash`          | Application hash at the frontier height                                                                               |
| `last_results_hash` | Results hash from consensus state at that height                                                                      |
| `last_block_id`     | Block id of **block 1**, copied from the previous summary or read from the block store the first time                 |
| Validator sets      | Current and next sets, plus the hashes of those sets                                                                  |
| `consensus_params`  | Consensus parameters, plus their hash                                                                                 |
| Change heights      | Last height the validator set or consensus parameters changed                                                         |

A load that does not recompute those hashes is rejected.

**Body** (`SummaryBody`). `state_snapshot` is the application state, protobuf-encoded and then compressed with zstd. After decompression it is an `AppStateSnapshot`: block height, app hash, chain id, epoch, state-trie root, frontier, CADO records (accounts and similar committed objects), epoch heights still in state, namespace registrations, validator and capacity-validator lists, and the active capacity validator.

Pinboard message bytes and pinboard index rows are not in that snapshot. Live posts sit above the frontier, so their blocks are still on disk and re-executing them rebuilds the index. See [Off-chain content and post metadata](./content-metadata).

When the frontier moves, epoch records whose whole epoch sits strictly inside heights `(1, frontier + 1)` are removed from application state before the app hash is taken. The snapshot therefore does not keep those old epoch objects. The latest-epoch alias stays.

## When the node writes the summary and deletes blocks

On each epoch-boundary commit, if the frontier is above 0, the application encodes and compresses a snapshot and keeps it in memory, keyed by frontier. A snapshot more than 100 blocks behind the newest one is dropped.

After the consensus node commits a block, it builds a summary when its frontier is greater than `end_height` on the saved header (no header counts as 0). It does not do this while replaying its own consensus log on startup. The steps are:

1. Read `ELD_SNAPSHOT_QUERY_TOKEN`. If it is missing or empty, the node logs an error and skips the summary.
2. ABCI-query `/frontier_appstate`. The request data is that token followed by the frontier as 8 little-endian bytes. A wrong token is rejected. A frontier the app has not snapshotted yet returns an empty body, and nothing is stored. The next commit tries again while the frontier is still ahead of the saved summary.
3. Check that the committed height equals the frontier, then build the header from consensus state and the compressed bytes.
4. Save the header and body, replacing the previous summary.
5. Delete block-store data and the transaction index for every height below `end_height + 1`.

The block at the frontier is included in that delete. Blocks from `end_height + 1` upward stay. If the chain tip is still the summary height, deletion waits until one more block exists, because the store will not delete the tip. On startup the node runs the same deletion again if a summary is present and the earlier pass did not finish. The summary itself is not deleted.

After that, a query for an old block or an old transaction hash has nothing local to return. What remains is the summary hash, the snapshot, and the raw tail that still has live posts.

The JSON-RPC method `summary` returns the current header. If `SH:` is missing, the error data is `summary not found`.

## What you can still check

Anyone with the header can recompute `summary_hash` and confirm it covers the validator sets, consensus parameters, app hash, and `body_hash`. Anyone with the body can hash the compressed bytes and match `body_hash`, then decompress and read application state at `end_height`.

You cannot rebuild the deleted blocks from the summary. The summary is the record that those blocks were applied and that application state at the frontier was this snapshot. Ordering and signatures for heights above the frontier are still in the raw blocks.

## Related documentation

- [Off-chain content and post metadata](./content-metadata) — what a post stores, and when its TTL lets the frontier move
- [Consensus](./consensus) — epochs and validator roles
- [Transactions](./transactions-overview) — `PostMessage` and the TTL field
