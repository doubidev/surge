# Stash iOS | Overseas access to mainland China services

For **users outside mainland China who need ordinary mainland services**. The goal is to route mainland traffic back to China while everything else stays direct, so everyday overseas usage is not sacrificed.

- **No domestic streaming**: iQiyi, Tencent Video, Youku, Bilibili, NetEase Cloud Music etc. enforce strict IP checks and need a dedicated unlock node. Out of scope (see "Extension" at the end).
- **DNS strategy**: real-IP split routing, compatibility first.

## Files

| File | Purpose |
|---|---|
| `config.yaml` | Complete config, import directly into Stash |
| `override-cn-groups.stoverride` | Optional override to re-partition policy groups by new naming rules without re-importing |
| `README.md` | This document |

## 1. Design overview

### Four egress layers

| Egress | Traffic | Notes |
|---|---|---|
| `DIRECT` | LAN, Apple push, Apple services | No proxy at all, fastest |
| `Overseas` | Google, YouTube, Telegram, GitHub, OpenAI etc. | Overseas local networks usually reach these already; this group is mainly for fixed egress or acceleration |
| `CN-Return` | Taobao, JD.com, 12306, WeChat, domestic banks, domestic sites | Core group, exits in mainland China |
| `Fallback` | Traffic matching no rule | `DIRECT` by default |

> Note: outside mainland China most overseas sites **are reachable directly**. So `Overseas` is not essential - it mainly solves "some services are blocked in your country" or "you need a specific region's IP". That is also why the fallback is direct rather than proxy - it saves battery and is faster.

### Rule order

```
LAN/private -> ad blocking -> Apple services -> domestic domains -> domestic IPs -> overseas proxy domains -> fallback
```

Two key ordering decisions:

1. **Private addresses come first**, with `no-resolve`, so LAN traffic is never grabbed by a proxy rule.
2. **Domestic domains before domestic IPs**. A domain rule match triggers no DNS lookup and is faster than `GEOIP`; only when no domain matches do the IP ranges act as backstop.

## 2. DNS (the focus of this design)

Stash **enables Fake-IP by default** and has no global off switch. "Real-IP split routing" here means `fake-ip-filter` excludes the domains that need real IPs.

What this config does:

- Adds `rule-set:cn-domain` and `geosite:cn` to `fake-ip-filter` as a whole -> **all domestic domains get real IPs**, so risk control, payments and IP checks in domestic apps work.
- Overseas domains keep using Fake-IP -> first-packet acceleration is preserved.

`fallback-filter` logic: if the domestic DNS returns empty, or the answer is not in mainland China, use the overseas DNS answer to avoid poisoning.

Also, `nameserver-policy` returns `rcode://name_error` for `rule-set:advertising` directly, which is cheaper than `REJECT`.

### Where `no-resolve` must stay

`RULE-SET,cn-cidr` and `GEOIP,CN` both carry `no-resolve`. Remove it and every domain is resolved before matching, noticeably hurting first-packet latency.

## 3. Deployment

1. **Prepare nodes**: edit the `proxies` section of `config.yaml` and fill in your real China-bound nodes.
2. **Name them properly**: policy groups select nodes by regex.
   - China-bound node names contain `CN-`, `China` or `Return`
   - Overseas node names contain `OV-`, `Overseas`, `HK`, `JP`, `SG`, `US`
   - A non-matching name is filtered out, leaving the group empty. If you do not want to rename, use `override-cn-groups.stoverride` to adjust the keywords.
3. **Import**: Stash -> Profiles -> Add -> Import `config.yaml` from file.
4. **Verify**: connect, open Taobao, and check that the domain hits `CN-Return` in the connection list.

### Node naming examples

```
CN-Shanghai-01    # ordinary China-bound, China Telecom
CN-Guangzhou-02   # ordinary China-bound, China Unicom
CN-BGP-03         # China-bound BGP relay
OV-HK-01          # overseas egress
```

### Benchmark URL for China-bound nodes

Set `benchmark-url` for China-bound nodes to a domestic URL (this config uses `https://www.baidu.com`). Testing a China-bound node against `gstatic.com` gives a latency number that means nothing.

## 4. iOS platform notes

| Limit | Impact | Mitigation |
|---|---|---|
| No `PROCESS-NAME` / `PROCESS-PATH` | Cannot route per app | Everything here routes by domain/IP, no process names needed |
| Tight memory limits | Large rule sets use more memory | Rule sets use the `text` format, 30%~40% smaller than `yaml` |
| Backgrounded apps get reclaimed | Reconnects drain battery | All groups set `lazy: true` to reduce background tests |

## 5. Battery and connection tuning

- Every policy group sets `lazy: true`, skipping automatic tests while unused.
- `interval: 300` is the latency-test interval; China routes are unstable, do not raise it too much.
- `tolerance: 80` (China-bound) / `50` (Overseas) suppress flapping between nodes.
- Consider `on-demand`: enable only on cellular or specific SSIDs, so home Wi-Fi does not run the proxy all the time.

## 6. Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Domestic sites fail to load | China-bound group is empty | Does the node name match the `filter` regex? |
| Region restriction still shown | Node exits outside mainland China, or CDN resolved overseas | Try another node; check `nameserver-policy` is effective |
| Taobao / bank app login fails | Got a Fake-IP | Confirm `rule-set:cn-domain` in `fake-ip-filter` is active |
| Overseas sites slow | Fallback sent them to China-bound | Check the connection list; add the domain to `proxy-domain` or a manual rule |
| Verification codes not arriving | DNS region differs from egress IP | Domestic apps must use domestic DNS |
| High battery drain | Rule sets too large or tests too frequent | Lower `interval` frequency, trim rule sets |

Debugging: Stash's "Connections" page shows the matched rule and egress policy for each connection; the HTTP API can also query the final match for a domain.

## 7. Extension: domestic streaming

Streaming is not included because it needs a **dedicated unlock node** - ordinary China-bound nodes usually cannot play iQiyi / Tencent Video licensed content.

If you need it, do it as a separate override, decoupled from the main config:

1. Prepare a separate streaming unlock node (usually labelled "streaming" / "unlock").
2. Add a `CN-Media` policy group containing only that node.
3. Place the streaming domain rule set **before** `cn-domain`, pointing at `CN-Media`.

Order matters: after `cn-domain`, streaming domains are matched by China-bound first and the unlock node is never used.

## 8. Rule set sources

All rule sets are vendored into this repository under `rules/stash/` and served from GitHub Pages, so the config no longer depends on `cdn.jsdelivr.net` for them. They are copies of the upstream lists (kept in sync by `scripts/update-rules.sh`).

| Rule set | Local file | Upstream |
|---|---|---|
| `cn-domain` | `rules/stash/cn-domain.txt` | Loyalsoldier/surge-rules `direct.txt` |
| `cn-cidr` | `rules/stash/cn-cidr.txt` | 17mon/china_ip_list `china_ip_list.txt` |
| `lan-cidr` | `rules/stash/lan-cidr.yaml` | Loyalsoldier/clash-rules `lancidr.txt` |
| `proxy-domain` | `rules/stash/proxy-domain.txt` | Loyalsoldier/surge-rules `proxy.txt` |
| `apple-domain` | `rules/stash/apple-domain.txt` | Loyalsoldier/surge-rules `apple.txt` |
| `advertising` | `rules/stash/advertising.txt` | Loyalsoldier/surge-rules `reject.txt` |
| `muse-domain` | `rules/stash/muse-domain.txt` | hand-maintained (Muse / Meta AI → `US`) |

Served as `https://doubidev.github.io/surge/rules/stash/<file>` with `interval: 86400` (daily). GitHub Pages has a 600 s cache, so edits propagate within minutes.

`muse-domain` is matched before `MATCH,Fallback` and sends Muse / Meta AI hosts to the `US` group.
