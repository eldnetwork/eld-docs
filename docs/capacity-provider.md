---
title: Run an Eld capacity provider
description: Allocate Eld storage slots, commit Merkle roots on-chain, pass capacity challenges, and earn verification rewards.
---

# Capacity providers

A capacity provider is someone who offers disk space to the network.

You pre-allocate a big file, prove you have the space with a Merkle root, register it on-chain, then store user content in part of that space. Periodically the network challenges you to prove you still have the data.

## What you do

1. Allocate a capacity file and split it into slots
2. Register on-chain with your Merkle root
3. Store user content in the open slots
4. Answer challenges when asked
5. Update the Merkle root whenever content changes

## Slot types (roughly)

| Slot type   | Approx. share | Purpose                                     |
| ----------- | ------------- | ------------------------------------------- |
| Proof slots | ~80%          | Deterministic data used only for challenges |
| Open slots  | ~20%          | Available for real user content             |

Chunk size is 1 KB. The layout is deterministic from a seed so everyone can verify it.

## Key transactions

- **RegisterCapacity** — first time you join
- **UpdateCapacityMerkleRoot** — after you store or remove content
- **UnregisterCapacity** — when you leave

Challenges happen over the peer-to-peer network. The capacity validator for the epoch picks some providers and asks them to return specific chunks + Merkle proofs. If you pass, you can earn rewards.

You can run this as a full node, a CLI daemon, or even a mobile app as long as it speaks the protocol.

For topics and message flows, see [Capacity provider P2P protocol](./capacity-provider-p2p-protocol).
