---
title: Chain summaries and content TTL
description: How Eld replaces old blocks with a chain summary once every live post’s TTL has passed that height.
---

# Chain summaries and content TTL

Once every post that was created at a certain height has expired, Eld throws away the old block bodies and replaces them with one small chain summary.

Most blockchains keep every block forever. Eld does not. A post says “keep me alive for N blocks.” While any post from a height is still inside that window, nodes keep the raw blocks. After every post that started at or before that height has expired, those blocks get replaced by a compact summary. Nodes can still agree on balances, stake, namespaces, and who the validators are without replaying the deleted history.

## What the frontier is

Every full node keeps a list of posts that have not expired yet. At the end of each block it:

1. Adds any new posts from that block
2. Drops posts whose expiry height has been reached
3. Sets the frontier to one less than the oldest remaining post’s creation height (or the current height if nothing is left)

The frontier only moves forward. Heights at and below the frontier no longer have any live posts, so it is safe to stop storing them as raw blocks.

Example: a post created at height 40 that expires at 80 holds the frontier at 39 until that post dies, even if older posts already expired.

```text
heights:  1 ........ 39 | 40 ........ 80 | 81 ........ tip
          summarized   | post still live | raw blocks kept
          frontier=39  | created at 40    |
```

The node is told about the new frontier only on epoch boundaries (every 20 blocks in the local-dev settings). Between those points the application still updates its internal frontier; the consensus side just waits for the epoch edge before building a new summary.

## What a summary contains

There is one summary on disk. A newer one replaces the previous one.

**Header** (small, checkable by anyone):

- The frontier height it covers
- Hashes of the header itself, the body, the application state, and the last results
- Current and next validator sets
- Consensus parameters

**Body** (the actual snapshot): Application state at the frontier height, protobuf-encoded and then compressed with zstd. After decompression you get accounts, namespaces, validator lists, the frontier, epoch info, and similar committed objects. Pinboard message bytes and their indexes are not in the snapshot — those live above the frontier and are still in the raw blocks that have not been summarized yet.

## When the node writes the summary and deletes blocks

On each epoch-boundary commit, if the frontier is ahead of the last saved summary:

1. The application creates a compressed snapshot of its state
2. After the consensus node commits the block, it queries the app for that snapshot (using a special token)
3. It builds the header, saves both header and body, then deletes all block data and transaction indexes for every height below the frontier

After that, queries for old blocks or old transaction hashes return nothing local. What remains is the summary plus the recent raw blocks that still contain live posts.

You can still verify the summary: anyone can recompute the hashes in the header and confirm they match. You cannot rebuild the deleted block bodies from the summary — that is intentional. The summary is the proof that those blocks were applied and that the application state at the frontier was this snapshot.

## Related documentation

- [Off-chain content and post metadata](./content-metadata)
- [Consensus](./consensus) — epochs and roles
- [Transactions](./transactions-overview) — `PostMessage` and TTL
