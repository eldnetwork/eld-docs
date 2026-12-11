# Eld — Investor one-pager

**Confidential · Fundraising**

> The decentralized scratchpad. Data that burns bright, then expires by protocol.

---

## Pitch

Blockchains were built to remember forever. Most useful digital state does not need forever — messages, sessions, agent scratch space, live feeds, short-lived credentials. Permanent storage makes those workloads expensive, heavy on nodes, and misaligned with what users want.

**Eld is a Proof-of-Stake chain where publishers set a TTL in blocks, commit a content hash on-chain, keep the bytes off-chain with capacity providers, and let both the payload and old block history go away when that lifetime ends.**

---

## Problem

- Archival chains grow without bound. Full nodes drift toward data centers.
- IPFS-style permanence and centralized “delete later” policies both miss: no protocol-enforced lifetime, or one operator decides retention.
- High-churn apps pay forever prices for minutes-of-value data — messaging, games, IoT, AI agents.

## Product

| Layer         | What Eld does                                                                                                        |
| ------------- | -------------------------------------------------------------------------------------------------------------------- |
| **On-chain**  | Content hash, publisher, TTL, optional namespace — not the file                                                      |
| **Off-chain** | Capacity providers hold bytes in slots; epoch challenges prove honesty                                               |
| **History**   | When every live post from a height has expired, nodes replace those blocks with one chain summary and prune the rest |

## Why Eld wins

1. **Protocol expiry** — Lifetime is consensus state, not a provider courtesy. After expiry, APIs stop serving the body; indexes and slot bytes are reclaimed.
2. **A chain that shrinks** — TTL on content drives the frontier. Summaries keep app state verifiable while deleting raw blocks — a structural cost edge vs archival L1s.
3. **Commodity participation** — ~1s BFT blocks, hash-only consensus load, capacity on laptops and edge hardware — not only archival full nodes.

## Market

Every category that already ships “expire this” in a centralized product is a candidate: ephemeral messaging, time-boxed file shares, game sessions, incident channels, disposable credentials, agent and IoT scratch pads. Eld sells the missing middle — verifiable while live, forgetful by design, without a platform retention policy.

## Status

- Live **2026 testnet**: pinboard, namespaces, staking, capacity providers
- **Chain summaries + TTL-gated content** in protocol — frontier advances with expired posts; nodes prune summarized heights
- Developer surface: REST, Tendermint RPC, Rust CLI, explorer, faucet, wallet paths

## Use of capital

Turn a working ephemeral protocol into a production network:

| Focus            | What it funds                                                     |
| ---------------- | ----------------------------------------------------------------- |
| **Protocol**     | Consensus, summaries, capacity proofs, mainnet readiness          |
| **Growth**       | Open testnet, docs, SDKs, early app and namespace demand          |
| **Distribution** | Wallet, explorer, mobile capacity — supply and demand at the edge |

Near-term roadmap: open testnet and public source → ELD economics → smart contracts and Solana bridge → mainnet → mobile wallet and mobile capacity provider.

---

## Close

**Build with fire. Leave no forever archive.**

- Website: [eld.network](https://www.eld.network)
- Explorer: [explorer.eld.network](https://explorer.eld.network)
- GitHub: [github.com/eldnetwork](https://github.com/eldnetwork)
- X: [@eld_network](https://x.com/eld_network)
- Litepaper: [docs.eld.network/litepaper](https://docs.eld.network/litepaper)

---

_For qualified investors. Not an offer to sell securities. Forward-looking statements involve risk; testnet state is not permanent._
