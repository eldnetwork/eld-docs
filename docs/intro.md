---
sidebar_position: 1
slug: /
title: Eld docs — ephemeral decentralized storage
description: Official Eld documentation hub — ephemeral content-addressed storage, quickstart, litepaper, CLI, and capacity providers.
---

# Eld docs

<picture>
  <source type="image/avif" srcSet="/img/mascot_500.avif" />
  <source type="image/webp" srcSet="/img/mascot_500.webp" />
  <img
    src="/img/mascot_500.png"
    alt="Eld mascot"
    width={250}
    height={310}
    loading="eager"
    decoding="async"
  />
</picture>

Eld is a blockchain for short-lived data.

Messages, files, session state, and app data that only need to exist for a while, then automatically disappear. You decide how long something should live (in blocks). The network keeps it available and checkable until that time, then stops serving it.

This is the practical docs site. For the longer “why” story, read the [litepaper](./litepaper).

## Start here

| Task                           | Go here                                                               |
| ------------------------------ | --------------------------------------------------------------------- |
| Wallet, faucet, first transfer | [Quickstart](./quickstart)                                            |
| Run a local node               | [eld-chain](https://github.com/eldnetwork/eld-chain) (Docker scripts) |
| Protocol overview              | [Litepaper](./litepaper)                                              |
| CLI commands                   | [Eld CLI](./eld-cli)                                                  |
| Common questions               | [FAQ](./faq)                                                          |

## Core topics

- [Accounts and addresses](./accounts-overview)
- [Transactions and fees](./transactions-overview)
- [Consensus and epochs](./consensus)
- [Blockchain compression (chain summaries)](./chain-summaries)
- [Content addresses (how data is named)](./content-addresses)
- [Custom namespaces](./namespaces)
- [Off-chain content and post metadata](./content-metadata)
- [Capacity providers](./capacity-provider) (people who store the data)

Also useful: [Roadmap](./roadmap) · [Website](https://www.eld.network) · [Explorer](https://explorer.eld.network)
