---
title: Eld custom namespaces
description: Register custom @namespace slugs on Eld and publish pinboard content under namespace paths.
---

# Custom namespaces

A namespace is a registered name like `@alice` that you own.

Once you register it, you can post content under clean paths like `/@alice/message123` instead of the long default pinboard path.

## How to register

```bash
eld-cli add-namespace mywallet alice
```

Rules for the slug: 3–32 characters, lowercase letters, numbers, and hyphens. No leading/trailing hyphens, no double hyphens. Some words (`eld`, `admin`, `pinboard`, etc.) are reserved.

## Posting under it

You must be the owner:

```bash
eld-cli post-pinboard-message mywallet ./note.txt --content-type text/plain --namespace alice
```

The content then lives at `/@alice/<message_id>`.

You can look up any namespace with the node’s REST API or the CLI (`eld-cli get-namespace alice`).

## Related documentation

- [Content addresses](./content-addresses) — path layout
- [Transactions](./transactions-overview) — `AddNamespace` and `PostMessage`
- [Eld CLI](./eld-cli)
