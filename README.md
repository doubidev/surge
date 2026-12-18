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
https://doubidev.github.io/surge/surge6-cn-return/surge.conf
```

**Stash**

```
https://doubidev.github.io/surge/stash-cn-return/config.yaml
```

After importing, edit the nodes in `[Proxy]` / `proxies` and follow the naming rules below. Details are in each directory's README.

### Mirrors

If the GitHub Pages domain is slow, swap the prefix:

| Prefix | Note |
|---|---|
| `https://doubidev.github.io/surge/` | Default, served by GitHub Pages |
| `https://raw.githubusercontent.com/doubidev/surge/main/` | GitHub Raw |
| `https://cdn.jsdelivr.net/gh/doubidev/surge@main/` | jsDelivr CDN |

Landing page with one-click copy buttons: <https://doubidev.github.io/surge/>

## Naming rules

Policy groups select nodes by regex - a name that does not match means an empty group:

| Group | Must contain | Example |
|---|---|---|
| China-bound | `CN-` / `China` / `Return` | `CN-Shanghai-01` |
| Overseas | `OV-` / `Overseas` / `HK` / `JP` / `SG` / `TW` | `OV-HK-01` |
| US | `US-` / `United States` / `USA` | `US-LA-01` |

## Rule sets

The rule sets the configs reference are **vendored in this repo** under `rules/`, not fetched from Loyalsoldier at runtime. Both configs point at the Pages URLs (`https://doubidev.github.io/surge/rules/...`), so the rule content is maintained here.

| Path | Content | Upstream |
|---|---|---|
| `rules/surge/reject.txt` | Ad blocking (Surge) | `Loyalsoldier/surge-rules` `reject.txt` |
| `rules/surge/apple.txt` | Apple services | `Loyalsoldier/surge-rules` `apple.txt` |
| `rules/surge/direct.txt` | Domestic domains | `Loyalsoldier/surge-rules` `direct.txt` |
| `rules/surge/cncidr.txt` | China IP ranges | `Loyalsoldier/surge-rules` `cncidr.txt` |
| `rules/surge/proxy.txt` | Overseas domains | `Loyalsoldier/surge-rules` `proxy.txt` |
| `rules/surge/muse.txt` | Muse (Meta AI) → US | hand-maintained |
| `rules/stash/*.txt` | Same lists in Stash text format | `Loyalsoldier/surge-rules` |
| `rules/stash/muse-domain.txt` | Muse (Meta AI) → US | hand-maintained |
| `rules/stash/lan-cidr.yaml` | Private addresses | `Loyalsoldier/clash-rules` `lancidr.txt` |
| `rules/stash/cn-cidr.txt` | China IP ranges | `17mon/china_ip_list` |

`rules/SOURCES.lock` records the sha256 of every vendored file. Refresh them with:

```bash
bash scripts/update-rules.sh            # show upstream diff (dry run)
bash scripts/update-rules.sh --apply    # overwrite rules/ and update the lock
bash scripts/update-rules.sh --check    # verify rules/ matches the lock (CI)
bash scripts/update-rules.sh --relock   # re-record hashes after editing a hand-maintained rule set
```

`rules/surge/muse.txt` and `rules/stash/muse-domain.txt` are hand-maintained (not fetched from an upstream list); they are still covered by `SOURCES.lock`.

## Updates

The first line of `surge.conf` is `#!MANAGED-CONFIG interval=86400`, so Surge pulls this file from the repository once a day. **After a push, clients pick it up the next day**; the Stash config must be updated manually in the app.

## CI

`.github/workflows/validate.yml` runs on every push and pull request:

- Stash `config.yaml` is valid YAML
- `surge.conf` has the required sections, `FINAL` last, and every rule references a defined policy
- `rules/` matches `rules/SOURCES.lock`
- Every rule URL in the configs resolves to a file in this repo
- No real node/subscription links are committed

## About nodes

All nodes under `[Proxy]` / `proxies` are placeholder examples (`127.0.0.1` / `example.com`); no real subscription data is included. Fill in your own nodes, and never commit subscription links.
