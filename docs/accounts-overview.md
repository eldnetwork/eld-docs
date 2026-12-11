---
title: Eld accounts and Ed25519 addresses
description: How Eld accounts work — Ed25519 addresses, balances, nonces, and creating wallets with eld-cli.
---

# Accounts and addresses

An account is just your address + balance + transaction counter (nonce).

The address comes from your public key. The wallet is the local file that holds your private key so you can sign things.

## How addresses work

1. You generate an Ed25519 keypair (private key → public key).
2. Hash the public key with SHA-256.
3. Take the first 20 bytes → that’s your address.

It looks like `0xe17404c417fa10cc04fdf73604fcacca8d0a687c` (with or without the `0x`).

Same private key always gives the same address. Different keys give different addresses.

## Create one with the CLI

```bash
eld-cli create-wallet mywallet
eld-cli get-wallet mywallet
```

Creating a wallet only makes the local key. The on-chain account appears the first time you receive tokens or send a transaction.

## Check balance and nonce

```bash
eld-cli get-account 0x<your_address>
```

The nonce starts at 0 and increases by 1 with every successful transaction from that account. The CLI usually handles this for you.

:::warning Private keys
Your private key lives in `wallets.json`. Anyone who gets that file can spend your tokens. Back it up and never share it.
:::

## Related documentation

- [Eld CLI](./eld-cli)
- [Transactions](./transactions-overview)
