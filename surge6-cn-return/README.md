# Surge 6 (iOS) | Overseas access to mainland China services

Same scenario as the Stash config: **you are outside mainland China and need ordinary mainland services**; everything else stays direct.

- **No domestic streaming**: iQiyi, Tencent Video, Bilibili, NetEase Cloud Music etc. need a dedicated unlock node.
- **DNS strategy**: real-IP split routing, compatibility first.

## Files

| File | Purpose |
|---|---|
| `surge.conf` | Complete Surge config, import directly |
| `README.md` | This document |

## 1. Surge vs Stash: the differences that matter

If you have seen the Stash config, these points matter. **The two configs cannot be converted into each other**:

| Dimension | Stash | Surge 6 |
|---|---|---|
| Format | YAML | INI-style sections (`[General]` etc.) |
| Rule sets | `rule-providers` + `RULE-SET` | `DOMAIN-SET` / `RULE-SET` with URLs inline |
| Policy groups | `proxy-groups` array | `[Proxy Group]`, one group per line |
| Node filter | `filter` / `exclude-filter` | `policy-regex-filter` (single parameter) |
| Per-domain DNS | `nameserver-policy` | `[Host]` section `DOMAIN-SET:... = server:...` |
| Real IP | `fake-ip-filter` | `always-real-ip` + `[Host]` mapping |
| Log level | `log-level` in config | **Removed in 6.1.0+, set in the app** |
| IP attribution | `GEOIP` (needs GeoIP DB) | `GEOIP` optional; this config uses the `cncidr` rule set |

## 2. Structure

### Five egress layers

| Egress | Traffic |
|---|---|
| `DIRECT` | LAN, Apple system services, Apple push |
| `Overseas` | Google, YouTube, Telegram, GitHub, OpenAI (HK/JP/SG/TW nodes) |
| `US` | US IPs matched by `GEOIP,US` and the Muse domain rule set (for OpenAI / US-only services) |
| `CN-Return` | Taobao, JD.com, 12306, WeChat, domestic banks |
| `Fallback` | Anything unmatched, direct by default |

The fallback is `DIRECT` on purpose: outside mainland China most overseas sites are reachable locally, and forcing everything through a proxy is only slower and more battery-hungry.

### Rule order

```
LAN -> ad blocking -> Apple system -> domestic domains -> domestic IPs -> overseas proxy domains -> Muse (US) -> US IPs (GEOIP,US) -> FINAL
```

`DOMAIN-SET` comes before IP ranges because a domain match needs no DNS lookup and is faster; only unmatched domains fall through to the `cncidr` IP ranges.

## 3. About GEOIP

Surge's `GEOIP` rule depends on the MaxMind GeoLite2 database, **bundled with the app and updated over the network periodically** (by default it pulls a 3.25 MB `.tar.gz` from `nssurge.com`).

Current state: **the China-bound direction does not use `GEOIP` (it uses the `cncidr` rule set); the US direction uses `GEOIP,US`**. They can coexist, because the `GEOIP` DB ships with the app and works without `geoip-maxmind-url` - it just stays at the bundled version.

### China-bound: `GEOIP,CN` really is less accurate than `cncidr`

This is backed by measurements, not a matter of taste.

**Method**: resolve common domestic sites, take the real egress IP, and look it up in the GeoLite2 DB used by Surge by default (built 2026-12-11, MD5 identical to the GitHub mirror `P3TERX/GeoLite.mmdb`).

| Site | Real IP | GeoIP verdict | Record field |
|---|---|---|---|
| `www.taobao.com` | `163.181.88.244` | **MY (Malaysia)** | registered = US |
| `www.icbc.com.cn` | `202.179.117.126` | **MY (Malaysia)** | registered = MY |
| `www.qq.com` | `43.169.32.67` | **SG (Singapore)** | registered = SG |
| `www.zhihu.com` | `43.159.108.169` | **SG (Singapore)** | registered = SG |
| `weixin.qq.com` | `124.156.190.237` | **HK** | registered = SG |
| `www.jd.com` | `115.231.223.3` | CN | - |
| `www.baidu.com` | `110.242.69.21` | CN | - |

**Root cause**: the IPs of Taobao, ICBC and the like are actually China BGP blocks of Alibaba Cloud / Tencent Cloud, but MaxMind decides by **registration country** rather than routing, and a large batch of domestic cloud blocks is marked as foreign. With `GEOIP,CN` they miss the China-bound rule and fall into "Overseas" or the direct fallback - domestic services leave through the wrong exit.

**Why cncidr is more accurate**: it is maintained by the community from routing announcements (BGP), and covers cloud providers' China blocks much more completely. For the same IPs, `cncidr` correctly matches `www.qq.com`'s `43.169.32.67` inside `43.168.0.0/14`.

Quantified sampling (~5000 random addresses per DB, compared with GeoIP):

| DB | Ranges | GeoIP says CN |
|---|---|---|
| Loyalsoldier `surge-rules/cncidr.txt` | 5431 | **98.06%** |
| 17mon `china_ip_list` | 7456 | 96.22% |

The reverse was checked too: **of IPs GeoIP calls CN, `cncidr` covers 304/304 = 100%**. So `cncidr` is wider than GeoIP: it only "sends home more often", never "misses a home-bound IP". For the China-bound scenario, one extra trip home is far better than leaking to an overseas exit.

Worth noting: the two CN lists differ a lot (only 1657 shared ranges), and `Loyalsoldier`'s version agrees with GeoIP better, so the config uses it.

**Alternative**: the `cncidr` rule set is plain text updated with the config, with no local database dependency.

Cross-check (each entry validated against the same GeoIP DB):

| Check | Result |
|---|---|
| IPs GeoIP calls CN, covered by `cncidr` | **304/304, 100%** |
| Random 3000 IPs inside `cncidr` ranges, GeoIP says not CN | 1.53% (mostly `114.112.x.x`-style cross-border ranges GeoIP marks as HK) |

In other words, **`cncidr` is no narrower than GeoIP, just wider** - a few IPs MaxMind assigns to HK/VN still go China-bound here. For this scenario that is safer: one extra trip home is better than a domestic service leaking to an overseas exit.

**What dropping the DB buys**:

- Saves 3.25 MB of local storage and persistent memory
- Avoids "first launch stuck downloading GeoIP" (especially on mainland networks)
- Rule behaviour is fully predictable, does not drift with MaxMind DB versions

**Trade-offs and responses**:

- `GEOIP,CN` is a single rule; `cncidr` is 5431 prefix matches. Surge indexes them with a trie internally, so the cost is negligible; note that iOS 6.0+ warns about memory when a config exceeds 5000 inline rules - `cncidr` is a remote `RULE-SET` and does not count toward that limit.
- When China IP ranges change, `cncidr` depends on the rule-set author's update frequency (usually daily). `interval=86400` is controlled by `#!MANAGED-CONFIG`, which is enough.
- If you really want `GEOIP`, uncomment line 102 of the config; the two can coexist (`GEOIP` goes after `cncidr` and only adds coverage).

### US direction: how `GEOIP,US` actually behaves

The config adds:

```ini
GEOIP,US,US,no-resolve
```

**It sits in section 7: after "domestic domains" and "domestic IPs", before `FINAL`.** The order cannot be changed. The previous section already showed GeoIP attribution errors: domestic cloud IPs are routinely marked MY/SG/HK, and plenty are marked US. Put `GEOIP,US` earlier and those mislabelled domestic IPs get grabbed by the US exit and domestic services break. After `cncidr` they are already stopped at section 5, and `GEOIP,US` only handles the rest.

**If you want more accuracy**, the thorough option is to replace `GEOIP,US` with a US IP range rule set (`ipdeny.com/ipblocks/data/aggregated/us-aggregated.zone`, 29721 ranges) converted locally into an `IP-CIDR` list. It was verified to cover the US ranges of Google, Microsoft, X, Fastly, Akamai and AWS, with zero overlap with `cncidr`. The cost is a ~29 MB remote file that is heavy to load on iOS, which is why it is off by default.

#### Point 1: `no-resolve` makes bare domain requests skip this rule

This is the most misunderstood part of `GEOIP`. With `no-resolve`, the rule **only applies to requests that already have an IP**:

| Request type | Matches `GEOIP,US`? |
|---|---|
| Direct connection to an IP literal (e.g. `https://1.2.3.4`) | yes |
| Domain, after an earlier IP rule resolved and cached it | yes |
| Domain, after only domain rules that all missed | no (no resolution triggered) |
| Domain, hitting the `FINAL` fallback | no |

In other words, **`GEOIP,US` is an "IP backstop", not a guarantee for all US sites**. What actually decides US sites is the `DOMAIN-SET,proxy.txt` domain rules. If you want "any US IP goes to the US exit", remove `no-resolve` - at the cost of resolving every domain first (slower first packet, and requests fail outright when DNS fails).

#### Point 2: the default DB's US coverage is incomplete

Measured with Surge's default DB (built 2026-12-11):

| IP | Verdict | Note |
|---|---|---|
| `8.8.8.8` | US | correct |
| `13.107.42.14` | US | Microsoft, correct |
| `104.244.42.1` | US | X/Twitter, correct |
| `151.101.1.69` | US | Fastly, correct |
| `23.215.0.136` | US | Akamai, correct |
| **`1.1.1.1`** | **no country field** | Cloudflare, record only has `registered_country: AU` |

`1.1.1.1` is not an isolated case: for anycast services like Cloudflare and Fastly, MaxMind often gives no `country`, only `registered_country`. Surge's `GEOIP` matches `country`, so **these IPs never match `GEOIP,US`** and fall to `FINAL`.

For the China-bound scenario this does not matter (the fallback is direct), but if you expected "all US IPs go to the US exit", there are gaps. Add `GEOIP,UNKNOWN` or `IP-ASN,13335,US` (13335 is Cloudflare's ASN) if needed.

#### Point 3: US node names must be distinct

With the `US` group added, the `Overseas` group regex no longer includes `US`, otherwise the same node would land in both groups. Current split:

| Group | Filter keywords | Name example |
|---|---|---|
| `CN-Return` | `CN-` / `China` / `Return` | `CN-Shanghai-01` |
| `Overseas` | `OV-` / `Overseas` / `HK` / `JP` / `SG` / `TW` | `OV-HK-01` |
| `US` | `US-` / `United States` / `USA` | `US-LA-01` |

Verified mutually exclusive, no cross-matches; distractor nodes like "Remaining traffic", "Expires on", "US-website" are correctly excluded. **If your US nodes are named `OV-US-01`, they get grabbed by `Overseas`** - rename or adjust the regex.

**If you insist on the GEOIP DB**, note:

- `geoip-maxmind-url` defaults to `https://nssurge.com/resource/geoip-database.tar.gz` and is directly downloadable (verified 200, 2.28 MB archive / 3.25 MB extracted). A GitHub mirror also works: `https://raw.githubusercontent.com/P3TERX/GeoLite.mmdb/download/GeoLite2-Country.mmdb`.
- MaxMind's official source `download.maxmind.com` **needs a license key** and returns 401 without one - do not put it in the config.
- To turn off auto-update: `disable-geoip-db-auto-update = true`. Moot anyway since no `GEOIP` rule uses it by default.

## 4. DNS design

Primary DNS is **ControlD's Hagezi Pro filtered resolver** (`https://freedns.controld.com/x-hagezi-pro`); domestic domains are assigned to AliDNS DoH separately in the `[Host]` section.

```ini
[General]
encrypted-dns-server = https://freedns.controld.com/x-hagezi-pro

[Host]
DOMAIN-SET:https://.../direct.txt = server:https://dns.alidns.com/dns-query
*.com.cn = server:https://dns.alidns.com/dns-query
```

### Why this split is mandatory

ControlD is anycast and schedules by proximity. In Southeast Asia the DNS exit lands in Singapore (Datacamp). Resolving domestic domains through it returns overseas CDN nodes. Measured:

| Domain | ControlD answer | AliDNS DoH answer |
|---|---|---|
| `www.taobao.com` | `163.181.81.62` (SG) | `42.101.76.224` (CN) |
| `www.jd.com` | `138.113.53.41` (SG) | `115.231.223.3` (CN) |
| `www.bilibili.com` | `164.52.1.59` (SG) | `139.159.241.37` (CN) |
| `www.qq.com` | `43.169.32.67` (SG) | `14.152.80.169` (CN) |

With everything on ControlD, Taobao, JD and Bilibili schedule their CDN in Singapore - stuttering video, slow images, occasional payment timeouts. That is the reason the `[Host]` line exists.

### `[Host]` does two jobs at once

`[Host]` matching happens before DNS resolution, so the line both hands domestic domains to AliDNS DoH (domestic CDN) and makes them return real IPs (no Fake-IP).

### Syntax notes

`[Host]` **does not support `DOMAIN-SUFFIX`**; only the wildcards `*` / `?`, matched against the whole hostname. So the gap-filler is `*.com.cn`, not `DOMAIN-SUFFIX,com.cn`. `*.com.cn` does not touch `foo.com.cn.evil.com`, because the whole string must end with that suffix.

`direct.txt` contains `.cn` but not second-level suffixes like `.com.cn`; sites such as `www.icbc.com.cn` rely on `*.com.cn`.

### About "DNS leak" checks

browserleaks, IPPure and similar tools judge whether the DNS resolver country matches the HTTP egress country. A China-bound config inherently fails this: domestic domains must use domestic DNS, overseas domains use overseas DNS, so the resolver necessarily spans countries.

**This is not a security issue** - your real ISP DNS is not leaked (all are public DoH). What actually matters is whether domestic domains resolve to domestic CDN, and the `[Host]` split guarantees that.

### Two layers of ad blocking

| Layer | Location | Purpose |
|---|---|---|
| DNS layer | ControlD Hagezi Pro | returns `0.0.0.0` on a hit, saving a connection |
| Rule layer | `DOMAIN-SET,reject.txt,REJECT-TINYGIF,pre-matching` | catches ads the DNS layer missed and raw-IP ads |

Stacking both adds a little matching overhead, but `pre-matching` is cheap on iOS. To keep only one layer, delete the rule-layer line.

```ini
[Host]
DOMAIN-SET:https://.../direct.txt = server:https://dns.alidns.com/dns-query, https://doh.pub/dns-query
```

`[Host]` entries match before DNS resolution, so for domestic domains they both specify the resolver and naturally return real IPs - the cleanest way to do "real-IP split routing" on Surge.

`always-real-ip` lists only the individual exemptions (Apple push, LAN, game NAT, WeChat etc.).

## 5. Deployment

1. **Fill in nodes**: edit `[Proxy]` and replace the example nodes.
2. **Naming rules**: policy groups select by regex.
   - China-bound nodes must contain `CN-`, `China` or `Return`
   - Overseas nodes must contain `OV-`, `Overseas`, `HK`, `JP`, `SG`, `TW`
   - US nodes must contain `US-`, `United States` or `USA` (`OV-US-01` gets grabbed by `Overseas`, rename it)
3. **Import**: Surge -> Profiles -> Import from file.
4. **Verify routing**: open Taobao and confirm the request list shows `CN-Return`.
5. **Verify DNS split**: resolve the same domestic domain with `dns.alidns.com` and ControlD and compare the IPs (different means `[Host]` works). Or use Surge's DNS query tool directly on `www.taobao.com` and expect a CN range.

### About the regex

The China-bound group filter looks like this:

```ini
policy-regex-filter=^(?!(?i:.*(Remaining|Expire|Expires|Traffic|Website)))(?i:.*(CN-|China|Return)).*$
```

The first half is a negative lookahead excluding distractor nodes common in airport subscriptions ("Remaining traffic", "Expires on", "Website"); the second half is the real condition.

**Both must be in the same regex**: Surge parameters can only be declared once; a second declaration silently overrides the first and the earlier condition stops working.

## 6. iOS notes

| Limit | Impact | Mitigation |
|---|---|---|
| `PROCESS-NAME` is macOS only | no per-app routing on iOS | this config routes by domain/IP only |
| > 5000 inline rules trigger a warning | high memory | everything uses `DOMAIN-SET`, compact indexing |
| Backgrounded apps get reclaimed | frequent reconnects drain battery | `[SSID Setting]` pauses on certain networks |

All rules here go through `DOMAIN-SET` / `RULE-SET`, none are inline, specifically to stay under the 5000-rule memory warning.

## 7. Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Domestic sites fail to load | China-bound group is empty | Does the node name match the regex? |
| No nodes visible in the group | wrong or overridden regex | confirm `policy-regex-filter` appears only once |
| Region restriction still shown | node exits outside mainland China | switch node; confirm `[Host]` mapping is active |
| Taobao / bank app misbehaves | got a Fake-IP | confirm the `[Host]` `DOMAIN-SET` line loaded |
| Cannot change log level | removed in 6.1.0+ | set it in More -> Diagnostics Settings |
| Domestic sites resolve to SG/HK | `[Host]` mapping inactive or domain missing from direct.txt | check Surge DNS log; add the domain to `[Host]` |
| Leak checker reports DNS leak | resolver country differs from egress | normal for this config, see section 4 |
| Ads still show | only one blocking layer left | confirm both ControlD and `reject.txt` are active |

## 8. Choosing between Surge and Stash

| Your situation | Suggestion |
|---|---|
| Already on Stash, config stable | keep the Stash config |
| Need per-app routing, script rewrites | Surge (`PROCESS-NAME` is macOS only) |
| Rule loading speed and memory | Surge's `DOMAIN-SET` indexing is more efficient |
| tvOS / visionOS | both support it; Stash has iCloud config sync |

## 9. Rule set sources

All rule sets are vendored into this repository under `rules/surge/` and served from GitHub Pages, so the config no longer depends on `raw.githubusercontent.com` for them. They are copies of the Loyalsoldier `surge-rules` release lists (kept in sync by `scripts/update-rules.sh`).

| Purpose | Local file | Upstream |
|---|---|---|
| Domestic domains | `rules/surge/direct.txt` | `Loyalsoldier/surge-rules` `direct.txt` |
| China IP ranges | `rules/surge/cncidr.txt` | `Loyalsoldier/surge-rules` `cncidr.txt` |
| Overseas proxy domains | `rules/surge/proxy.txt` | `Loyalsoldier/surge-rules` `proxy.txt` |
| Apple services | `rules/surge/apple.txt` | `Loyalsoldier/surge-rules` `apple.txt` |
| Ad blocking | `rules/surge/reject.txt` | `Loyalsoldier/surge-rules` `reject.txt` |
| Muse (Meta AI) | `rules/surge/muse.txt` | hand-maintained |
| LAN | Surge built-in `LAN` rule set | — |

Served as `https://doubidev.github.io/surge/rules/surge/<file>`. GitHub Pages has a 600 s cache, so edits made here propagate within minutes; the profile's `#!MANAGED-CONFIG interval=86400` still pulls the config daily.

To refresh the copies: `bash scripts/update-rules.sh` (downloads the upstream lists, checks them, prints a diff summary).
