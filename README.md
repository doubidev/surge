# surge

Proxy configs for **accessing mainland China services from overseas**. Two implementations, one scenario, **not interchangeable - pick the one matching your client**.

| Directory | Client | Notes |
|---|---|---|
| [`surge6-cn-return/`](surge6-cn-return/) | Surge 6 (iOS / macOS / tvOS) | `surge.conf`, INI section format |
| [`stash-cn-return/`](stash-cn-return/) | Stash (iOS) | `config.yaml`, YAML format |

## Scenario

You are outside mainland China and need mainland services such as Taobao, JD.com, 12306, WeChat, and domestic banks. Everything else stays direct, so everyday overseas browsing is unaffected.

- Domestic streaming services (iQiyi / Tencent Video / Bilibili / NetEase Cloud Music) are **not** included - they need a dedicated unlock node and are out of scope.
- DNS strategy: real-IP split routing, compatibility first.

## Use it directly

**Surge 6**

```
https://raw.githubusercontent.com/doubidev/surge/main/surge6-cn-return/surge.conf
```

**Stash**

```
https://raw.githubusercontent.com/doubidev/surge/main/stash-cn-return/config.yaml
```

After importing, edit the nodes in `[Proxy]` / `proxies` and follow the naming rules below. Details are in each directory's README.

## Naming rules

Policy groups select nodes by regex - a name that does not match means an empty group:

| Group | Must contain | Example |
|---|---|---|
| China-bound | `CN-` / `China` / `Return` | `CN-Shanghai-01` |
| Overseas | `OV-` / `Overseas` / `HK` / `JP` / `SG` / `TW` | `OV-HK-01` |
| US (Surge only) | `US-` / `United States` / `USA` | `US-LA-01` |

## Updates

The first line of `surge.conf` is `#!MANAGED-CONFIG interval=86400`, so Surge pulls this file from the repository once a day. **After a push, clients pick it up the next day**; the Stash config must be updated manually in the app.

## About nodes

All nodes under `[Proxy]` / `proxies` are placeholder examples (`127.0.0.1` / `example.com`); no real subscription data is included. Fill in your own nodes, and never commit subscription links.
