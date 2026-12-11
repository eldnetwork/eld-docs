---
title: Off-chain content and post metadata
description: How an Eld post is added — signed metadata on the node, file bytes in capacity slots — and how TTL expiry removes both.
---

# Off-chain content and post metadata

An Eld post is two records that share one lifetime. The **metadata** says who published, which bytes they signed, and the block height when the post ends. The **content** is those bytes. Validators agree on the metadata by executing a `PostMessage` transaction. The bytes are not a field of that transaction and are not part of `app_hash`. They sit in capacity-provider slots, keyed by a hash of the file, and are served only while the post is inside its TTL.

That split is what makes short-lived data cheap to replicate. Every full node stores a small index row. The file is held by nodes that have registered disk. When the TTL ends, queries stop returning the file, the index row is deleted, and the slot bytes are deleted once no live post still names that hash. The same expiry is what lets old blocks be [summarized](./chain-summaries).

## Identifiers

The client hashes the file before it asks a node to post.

| Name          | How it is computed                       | What it names                                                                                |
| ------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------- |
| `content_key` | Hex SHA-256 of the raw file bytes        | The blob. Two posts of the same bytes share one key and one slot copy.                       |
| `message_id`  | Hex SHA-256 of the user signing preimage | This post. The preimage is the canonical JSON of the signed fields, then the raw file bytes. |

`expires_height` on the signed request is a **duration in blocks**, not an absolute height. `0` means the chain default (`default_pinboard_post_ttl_blocks`, 1000 in the local-dev parameter set). When the transaction is delivered, the node sets the stored expiry to `committed_height + duration`.

Allowed `content_type` values are `text/plain`, `application/json`, and `image/png`. A post has at most four tags, and each tag is at most 64 bytes. Address-shaped tags are stored as `0x` plus lowercase hex.

## How a post is added

1. **Sign.** The publisher’s wallet builds `content_key` and `message_id`, picks a TTL, visibility, optional topic, tags, and optional namespace, and signs the preimage with their Ed25519 key. The signature is over the metadata and the file bytes together, so a different file will not verify under the same `message_id`.

2. **Submit.** The client sends the file and the signed request to a node (`POST /v1/pinboard/messages:submit`, or `eld-cli post-pinboard-message`). The node checks the content type, the hashes, the signature, and, when a namespace is set, that the namespace is registered and the signer is its owner.

3. **Hold the bytes locally.** If this node does not already have the blob in a capacity slot, it writes a **temp blob** under `content_key`. That copy expires after 15 minutes. It exists so the node still has the file when the block commits. It is not consensus state. Another validator does not need this temp row in order to accept the transaction.

4. **Broadcast `PostMessage`.** The receiving node wraps the user request in a transaction sent by the node’s validator wallet (`ELD_POST_MESSAGE_VALIDATOR_WALLET`). That account pays the chain fee. The user’s `fee_amount` is inside the signed request. The transaction carries the metadata fields and the user signature. The file stays in the temp blob and, after commit, in capacity slots.

5. **Deliver.** Every validator checks the namespace rule again and stages the metadata. A validator with no local copy of the file still accepts the transaction, so a missing blob cannot stall the block. The staged row uses the absolute expiry height from the duration above.

6. **Commit.** The metadata row and its indexes are written to RocksDB: by message id, by namespace path when one was set, by wallet, by tag, by expiry height, and by commit height. A refcount for `content_key` goes up by one. If this node still has the temp blob, it copies the bytes into capacity slots (chunked) and deletes the temp row. If it does not, it asks peers to sync that `content_key` after commit.

```text
client                receiving node                 every validator
  |  file + signature       |                              |
  |------------------------>| temp blob (15 min)           |
  |                         | PostMessage tx ------------->| stage metadata
  |                         |                              | commit index row
  |                         | slots <--- temp blob         | slots, or sync from peers
```

The path you fetch later is `/@eld/pinboard/post/{wallet}/{message_id}`, or `/@{namespace}/{message_id}` when the post used a namespace. The registry record for the namespace itself stays at `/@eld/namespace/{slug}` and is ordinary application state, not pinboard metadata.

## What is stored where

**In the block, until that height is summarized.** The `PostMessage` transaction: validator sender, original signer and public key, `content_key`, `message_id`, TTL duration, visibility, topic, tags, content type, user fee, the validator’s receive timestamp, the user signature, and the optional namespace.

**In each full node’s RocksDB, for as long as the post is live.** `PinboardMessageMetadata`:

- `message_id`, `original_signer`, `content_key`, `content_type`
- `expires_height` — absolute block height
- `visibility`, `topic`, `tags`
- `committed_height`, `received_timestamp`
- `namespace`, when the post used one

Plus the secondary indexes and the per-`content_key` refcount. These rows are how queries find a post. They are not hashed into `app_hash`. `app_hash` covers block height, epoch, the state-trie root, validators, capacity registrations, failed-proof counts, and the [frontier](./chain-summaries).

**In capacity slots, off the chain record.** The file bytes, under `content_key`. A slot copy is shared by every live post with that hash. The provider’s on-chain Merkle root is a separate capacity transaction; it is how the network checks that registered disk still holds data, not a second copy of the post metadata.

A node that syncs by replaying blocks above the frontier rebuilds the index by executing those `PostMessage` transactions again. Posts older than the frontier have already expired, so their blocks can be gone.

## How it expires

Expiry is the absolute `expires_height` on the metadata row. At the end of each block, every post with `expires_height` less than or equal to the current height leaves the in-memory live set. A background worker then, for each dropped message id:

1. Deletes the metadata row, the namespace path key if any, and the wallet, tag, commit, and expiry index entries.
2. Decrements the `content_key` refcount.
3. When the refcount hits zero, deletes the bytes from capacity slots. A second post of the same file keeps the bytes until it expires too.

Reads use the same height check before that worker runs. `GET /v1/pinboard/post` and the post list load the metadata either way, and they set `blob_status` to `expired` and omit the body when `current_height >= expires_height`. A body that is still inside the TTL but not in local slots is `missing`. A body that is present is `available` and returned as base64.

A separate garbage-collection pass walks the pinboard index every few seconds and deletes slot bytes whose latest referencing post is already expired. That covers copies the metadata prune did not remove.

Once the oldest live post is gone, the frontier can move, and a later epoch boundary can replace the blocks at and below that frontier with a chain summary. The summary keeps application state at that frontier: accounts, namespaces, stake, and the frontier value. The deleted post is gone with its block.

```bash
eld-cli post-pinboard-message <wallet> ./note.txt \
  --content-type text/plain \
  --expires-height 1000
```

`--expires-height` is the duration in blocks. The default in the CLI is 1000, the same as the local-dev chain default.

## Related documentation

- [Chain summaries and content TTL](./chain-summaries) — how expiry of the oldest post lets nodes drop old blocks
- [Transactions](./transactions-overview) — `PostMessage` fields
- [Content addresses](./content-addresses) — pinboard paths and content ids
- [Custom namespaces](./namespaces) — owner check and `/@{slug}/{message_id}`
- [Capacity provider](./capacity-provider) — slots that hold the bytes
