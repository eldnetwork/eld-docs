---
title: Eld CADO paths and content IDs
description: Content-addressed data objects (CADO) in Eld — paths, content IDs, integrity, deduplication, and lookups.
---

# Content addresses

Data is named by its content, not by where it lives.

This gives you integrity (the name always points to the same bytes) and makes duplicates automatic.

## Two main things

1. **CADO paths** — structured names for typed objects (accounts, namespaces, manifests, etc.)
2. **Content IDs** — hashes of the raw file bytes (used for actual storage and peer-to-peer sync)

## CADO path examples

Account:

```text
/@eld/account/0xe17404c417fa10cc04fdf73604fcacca8d0a687c
```

Namespace registry:

```text
/@eld/namespace/alice
```

Pinboard post (default):

```text
/@eld/pinboard/post/0x<wallet>/0x<message_id>
```

Post under a custom namespace:

```text
/@alice/0x<message_id>
```

You can query them with:

```bash
eld-cli get-cado '/@eld/account/0x...'
```

## Content IDs

The actual file is split into chunks. Each chunk gets a hash. Those are summarized into one `content_id`. Peers use this ID to find and fetch the bytes.

While a post is still within its TTL, anyone can fetch the bytes and check that they match the on-chain hash. After the TTL, the network stops serving them.

## Related documentation

- [Custom namespaces](./namespaces)
- [Off-chain content and post metadata](./content-metadata)
- [Capacity provider P2P protocol](./capacity-provider-p2p-protocol)
