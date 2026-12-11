---
title: Eld transactions and fees
description: Signed Eld transactions — envelope fields, types, fees, and how validators order and validate on-chain actions.
---

# Transactions and fees

Every action on Eld is a signed transaction.

You describe what you want to do, attach a nonce and fee, sign it with your key, and send it to a node. Validators include it in a block. If anything is wrong (bad signature, wrong nonce, not enough balance), it may sit in the block but nothing changes.

## What’s inside a transaction

- **Payload** — what you’re doing (transfer, stake, post, etc.)
- **Nonce** — must be exactly one higher than your last one
- **Fee** — paid from your balance
- **Signature** — proves it came from you

## Common transaction types

| What                     | Who uses it            | Purpose                                  |
| ------------------------ | ---------------------- | ---------------------------------------- |
| Transfer                 | Anyone                 | Send tokens                              |
| Stake / Unstake          | Anyone                 | Lock tokens to help secure the network   |
| RegisterCapacity         | Storage providers      | Tell the network “I have this much disk” |
| UpdateCapacityMerkleRoot | Storage providers      | Update the proof after storing new data  |
| PostMessage              | Validators (for users) | Put a short-lived post on the pinboard   |
| AddNamespace             | Anyone                 | Register a name like `@alice`            |

Example transfer:

```bash
eld-cli transfer alice 0xrecipient 1000000
```

For pinboard posts, the transaction carries the content hash and TTL; the file bytes stay off-chain. See [Off-chain content and post metadata](./content-metadata).

## What can go wrong

- Not enough tokens for the amount + fee
- Nonce out of order
- Trying to post under a namespace you don’t own
- Capacity registration with zero space

The CLI usually calculates the fee and nonce for you.

## Related documentation

- [Accounts](./accounts-overview)
- [Consensus](./consensus) — epochs and validator roles
- [Capacity provider](./capacity-provider)
- [Custom namespaces](./namespaces)
- [Content addresses](./content-addresses)
- [Eld CLI](./eld-cli)
