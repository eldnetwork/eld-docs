---
title: Eld BFT consensus and epochs
description: How Eld validators agree on block order, finality, and role rotation with Byzantine Fault Tolerant consensus.
---

# Consensus and epochs

Consensus is how all the nodes agree on the order of transactions.

Eld uses [Tendermint](https://docs.tendermint.com/) (a Byzantine Fault Tolerant system). Validators propose blocks and vote. Once more than 2/3 of the voting power says “yes,” the block is final and won’t be rolled back (unless more than 1/3 of the validators are actively trying to break things).

## Epochs

An epoch is just a fixed number of blocks. At the end of every epoch the network re-assigns roles:

- Which validators will produce and confirm blocks next
- Which capacity providers are active for storing data
- Which one validator will run the storage challenges for that epoch

This keeps things rotating so no single group controls everything forever.

## The three roles

- **Consensus validators** — agree on block order and finality (chosen by stake)
- **Capacity providers** — actually store the user data and answer challenges
- **Capacity validator** (one per epoch) — checks that providers still have the data they claimed

The chain stays fast because the actual file bytes live off-chain with the capacity providers. The chain only stores the hashes and the proofs.

## Related documentation

- [Capacity provider](./capacity-provider) — registration, slots, Merkle commitments, and on-chain updates
- [P2P protocol (capacity provider)](./capacity-provider-p2p-protocol) — how challenges and proofs are exchanged
- [Content addresses](./content-addresses) — how content is named
- [Chain summaries and content TTL](./chain-summaries) — how expired posts let nodes replace old blocks with one summary
