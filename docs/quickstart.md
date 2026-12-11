---
title: Get started with Eld
description: Quickstart for Eld testnet — install eld-cli, create a wallet, request faucet tokens, and send your first transfer.
---

# Get started with Eld

Get a wallet, grab test tokens, and send your first transfer in a few commands.

These steps use the public testnet. Tokens have no real value.

## 1. Get the CLI

Download `eld-cli` for your system (check releases). Point it at the testnet if it doesn’t already default there.

Full command list: [Eld CLI reference](./eld-cli).

## 2. Create a wallet

```bash
eld-cli create-wallet alice
eld-cli get-wallet alice
```

This creates a local file (usually `wallets.json`) with your private key. Keep that file private.

## 3. Get test tokens

```bash
eld-cli request-faucet 0x<your_address>
eld-cli get-account 0x<your_address>
```

## 4. Send tokens

```bash
eld-cli transfer alice 0x<recipient_address> 1000000
```

That’s it. You now have a working account on the testnet.

## Next steps

- Understand the protocol → [Litepaper](./litepaper)
- Register a name like `@alice` → [Namespaces](./namespaces)
- Post short-lived content → [CLI](./eld-cli) pinboard commands
- Store data for others → [Capacity provider](./capacity-provider)
