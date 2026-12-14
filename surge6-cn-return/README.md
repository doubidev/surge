# Surge 6 (iOS) · 海外用户回国访问配置

与 Stash 版同场景：**人在海外，需要访问中国内地普通服务**，其余流量保持本地直连。

- **不含国内流媒体**：爱奇艺、腾讯视频、B站、网易云等需专门解锁节点。
- **DNS 策略**：真实 IP 分流，兼容性优先。

## 文件清单

| 文件 | 作用 |
|---|---|
| `surge.conf` | 完整 Surge 配置，可直接导入 |
| `README.md` | 本文档 |

## 一、Surge 与 Stash 的关键差异

如果你之前看过 Stash 版，这几点必须注意，**两套配置不能互转**：

| 维度 | Stash | Surge 6 |
|---|---|---|
| 格式 | YAML | INI 风格分段（`[General]` 等） |
| 规则集 | `rule-providers` + `RULE-SET` | `DOMAIN-SET` / `RULE-SET` 直接写 URL |
| 策略组 | `proxy-groups` 数组 | `[Proxy Group]` 每行一组 |
| 节点筛选 | `filter` / `exclude-filter` | `policy-regex-filter`（仅一个参数） |
| 按域名指定 DNS | `nameserver-policy` | `[Host]` 段 `DOMAIN-SET:... = server:...` |
| 真实 IP | `fake-ip-filter` | `always-real-ip` + `[Host]` 映射 |
| 日志级别 | 配置内 `log-level` | **6.1.0+ 已移除，改为 App 内设置** |
| IP 归属判断 | `GEOIP`（需 GeoIP 库） | `GEOIP` 可选；本配置改用 `cncidr` 规则集 |

## 二、结构说明

### 五层出口

| 出口 | 承载流量 |
|---|---|
| `DIRECT` | 局域网、苹果系统服务、苹果推送 |
| `🌍 海外` | Google、YouTube、Telegram、GitHub、OpenAI（HK/JP/SG/TW 节点） |
| `🇺🇸 美国` | `GEOIP,US` 命中的美国 IP（需 OpenAI / 美区服务时用） |
| `🇨🇳 回国` | 淘宝、京东、12306、微信、国内银行 |
| `🐟 兜底` | 未命中任何规则的流量，默认直连 |

兜底设为 `DIRECT` 是有意的：人在海外时多数海外站点本地本来就通，全量走代理只会更慢更耗电。

### 规则顺序

```
局域网 → 广告拦截 → 苹果系统 → 国内域名 → 国内 IP → 海外代理域名 → 美国 IP(GEOIP,US) → FINAL
```

`DOMAIN-SET` 放在 IP 段之前，是因为域名规则命中时不需要 DNS 解析，速度更快；只有域名没命中才由 `cncidr` 的 IP 段兜底。

## 三、关于 GEOIP

Surge 的 `GEOIP` 规则依赖 MaxMind GeoLite2 数据库，**该数据库随 App 打包，但会定期联网更新**（默认从 `nssurge.com` 拉 3.25MB 的 `.tar.gz`）。

本配置的现状是：**回国方向不用 `GEOIP`（用 `cncidr` 规则集），美国方向用了 `GEOIP,US`**。两者可以混用，因为 `GEOIP` 用的库本来就随 App 自带，不配 `geoip-maxmind-url` 也能工作，只是版本会停在 App 内置的那一版。

### 回国方向：GEOIP,CN 确实不如 cncidr 准

这一点有实测数据支撑，不是口味问题。

**测试方法**：解析国内常用站点，取真实出口 IP，再用 Surge 默认源那份 GeoLite2 库（构建于 2026-12-11，与 GitHub 镜像 `P3TERX/GeoLite.mmdb` 的 MD5 完全一致）查归属。

| 站点 | 真实 IP | GeoIP 判定 | 记录字段 |
|---|---|---|---|
| `www.taobao.com` | `163.181.88.244` | **MY（马来西亚）** | registered = US |
| `www.icbc.com.cn` | `202.179.117.126` | **MY（马来西亚）** | registered = MY |
| `www.qq.com` | `43.169.32.67` | **SG（新加坡）** | registered = SG |
| `www.zhihu.com` | `43.159.108.169` | **SG（新加坡）** | registered = SG |
| `weixin.qq.com` | `124.156.190.237` | **HK** | registered = SG |
| `www.jd.com` | `115.231.223.3` | CN | — |
| `www.baidu.com` | `110.242.69.21` | CN | — |

**问题根源**：淘宝、工行这些站点的 IP 实际是阿里云/腾讯云在国内的 BGP 段，但 MaxMind 按**注册地**而非路由归属判定，大批国内云段被标成了境外。用 `GEOIP,CN` 的话，它们不会命中回国规则，会掉进「海外」组或兜底直连——国内服务直接走错出口。

**cncidr 为什么更准**：它由社区按路由宣告（BGP）维护，云厂商的国内段收录更完整。同一批 IP 用 `cncidr` 判定，`www.qq.com` 的 `43.169.32.67` 就落在 `43.168.0.0/14` 内，正确命中。

抽样量化（每库随机取约 5000 个地址，与 GeoIP 对比）：

| 库 | 段数 | 抽样中 GeoIP 判 CN 的比例 |
|---|---|---|
| Loyalsoldier `surge-rules/cncidr.txt` | 5431 | **98.06%** |
| 17mon `china_ip_list` | 7456 | 96.22% |

反过来也验证过：**GeoIP 判为 CN 的 IP，`cncidr` 覆盖 304/304 = 100%**。也就是说 `cncidr` 的口径比 GeoIP 更宽，只会"多送回国"，不会"漏掉回国"。对回国场景，多送一次回国远好于漏到海外出口。

顺带一提，两份 CN 库差异不小（交集仅 1657 段），`Loyalsoldier` 版与 GeoIP 的一致性反而更好，所以配置里用它。

**替代方案**：`cncidr` 规则集作为纯文本随配置一起更新，不依赖任何本地数据库。

实测对比（用同一份 GeoIP 库逐条校验）：

| 检查项 | 结果 |
|---|---|
| GeoIP 判为 CN 的 IP，`cncidr` 是否覆盖 | **304/304，100%** |
| `cncidr` 段内随机 3000 个 IP，GeoIP 判为非 CN | 1.53%（多为 `114.112.x.x` 这类 GeoIP 标成 HK 的跨境段） |

也就是说，**`cncidr` 的覆盖面不小于 GeoIP，只是口径更"宽"**——少数被 MaxMind 划给 HK/VN 的 IP，`cncidr` 仍会送去回国。对回国场景这反而更安全：宁可多走一次回国，也不要让国内服务漏到海外出口。

**不设数据库的收益**：

- 省 3.25MB 本地存储 + 常驻内存
- 不会出现"首次启用卡在下载 GeoIP"的问题（国内网络下尤其明显）
- 规则行为完全可预期，不随 MaxMind 的库版本漂移

**代价与应对**：

- `GEOIP,CN` 是单条规则匹配，`cncidr` 是 5431 条前缀匹配。Surge 内部用前缀树索引，开销可忽略；但要注意 iOS 6.0+ 对配置内规则数超 5000 有内存提示——`cncidr` 走的是远程 `RULE-SET`，不计入该阈值。
- 国内 IP 段变更时，`cncidr` 依赖规则集作者的更新频率（通常每日）。`interval=86400` 已由 `#!MANAGED-CONFIG` 控制，够用。
- 若你确实想用 `GEOIP`，把配置第 102 行取消注释即可，两者可以并存（`GEOIP` 放在 `cncidr` 之后，只做补充）。

### 美国方向：`GEOIP,US` 的实际行为

配置里新增了：

```ini
GEOIP,US,🇺🇸 美国,no-resolve
```

**位置在第 7 段，也就是「国内域名」「国内 IP」之后、`FINAL` 之前。** 顺序不能调。上一节已经验证了 GeoIP 的归属误差：把国内云 IP 标成 MY/SG/HK 是常态，标成 US 的也不少。`GEOIP,US` 若放在前面，这些被误标的国内 IP 会被抢到美国出口，国内服务直接不通。放在 `cncidr` 之后，它们已被第 5 段拦住，`GEOIP,US` 只处理剩下的。

**如果你追求准确性**，更彻底的做法是把 `GEOIP,US` 换成美国 IP 段规则集（`ipdeny.com/ipblocks/data/aggregated/us-aggregated.zone`，29721 段），并在本地转成 `IP-CIDR` 列表。已实测该清单覆盖 Google、Microsoft、X、Fastly、Akamai、AWS 的美国段，与 `cncidr` 零重叠。代价是多一份 29MB 级的远程文件，iOS 上加载偏重，所以默认没启用。

#### 关键点一：`no-resolve` 会让纯域名请求跳过这条规则

这是 `GEOIP` 最容易被误解的地方。加了 `no-resolve` 后，规则**只对已经拿到 IP 的请求生效**：

| 请求类型 | 是否命中 `GEOIP,US` |
|---|---|
| 直接连 IP 字面量（如 `https://1.2.3.4`） | ✅ 命中 |
| 域名，且前面已有 IP 规则触发过解析并缓存 | ✅ 命中 |
| 域名，前面全是域名规则且都没命中 | ❌ 跳过（不触发解析） |
| 域名，但 `FINAL` 兜底 | ❌ 不经过 |

换句话说，**`GEOIP,US` 更适合当"IP 兜底"，不能指望它覆盖所有美国站点**。真正决定美国站点走向的还是 `DOMAIN-SET,proxy.txt` 那一堆域名规则。如果你想要"凡美国 IP 都走美国出口"的强效果，得去掉 `no-resolve`——代价是每个域名请求都会先解析一次，首包变慢，且 DNS 失败时请求直接报错。

#### 关键点二：默认库的 US 判定并不完整

用 Surge 默认源那份库（构建于 2026-12-11）实测：

| IP | 判定 | 说明 |
|---|---|---|
| `8.8.8.8` | US | 正确 |
| `13.107.42.14` | US | 微软，正确 |
| `104.244.42.1` | US | X/Twitter，正确 |
| `151.101.1.69` | US | Fastly，正确 |
| `23.215.0.136` | US | Akamai，正确 |
| **`1.1.1.1`** | **无 country 字段** | Cloudflare，记录里只有 `registered_country: AU` |

`1.1.1.1` 这种情况不是个例：Cloudflare、Fastly 这类 Anycast 服务的地址，MaxMind 经常给不出 `country`，只给 `registered_country`。而 Surge 的 `GEOIP` 匹配的是 `country`，所以**这些 IP 不会命中 `GEOIP,US`**，会落到 `FINAL` 兜底。

对回国场景这没有影响（兜底是直连），但如果你原本期待"美国 IP 全走美国出口"，会有漏网。必要时补一条 `GEOIP,UNKNOWN` 或 `IP-ASN,13335,🇺🇸 美国`（13335 是 Cloudflare 的 ASN）。

#### 关键点三：US 节点命名必须区分开

加了 `🇺🇸 美国` 组后，`🌍 海外` 组的正则里去掉了 `US`，否则同一个节点会同时进两个组。现在的分工：

| 组 | 筛选关键词 | 命名示例 |
|---|---|---|
| `🇨🇳 回国` | `CN-` / `回国` / `国内` | `CN-上海-01` |
| `🌍 海外` | `OV-` / `海外` / `HK` / `JP` / `SG` / `TW` | `OV-HK-01` |
| `🇺🇸 美国` | `US-` / `美国` | `US-LA-01` |

已实测验证三组互斥，无交叉命中；`剩余流量`、`套餐到期`、`US-官网` 这类干扰节点均被正确排除。**如果你的美国节点命名是 `OV-US-01` 这种，它会被 `OV-` 抓进海外组**，需要改名或调整正则。

**如果坚持要用 GEOIP 数据库**，注意两点：

- `geoip-maxmind-url` 默认指向 `https://nssurge.com/resource/geoip-database.tar.gz`，可直接下载（已实测 200，2.28MB 压缩包 / 3.25MB 解压后）。也可换成 GitHub 镜像 `https://raw.githubusercontent.com/P3TERX/GeoLite.mmdb/download/GeoLite2-Country.mmdb`。
- MaxMind 官方源 `download.maxmind.com` **需要 license key**，直连返回 401，不要写进配置。
- 想彻底关掉自动更新：`disable-geoip-db-auto-update = true`。但既然不用 `GEOIP` 规则，关不关都无影响。

## 四、DNS 设计

当前主 DNS 是 **ControlD 的 Hagezi Pro 过滤版**（`https://freedns.controld.com/x-hagezi-pro`），国内域名由 `[Host]` 段单独指派给阿里 DoH。

```ini
[General]
encrypted-dns-server = https://freedns.controld.com/x-hagezi-pro

[Host]
DOMAIN-SET:https://.../direct.txt = server:https://dns.alidns.com/dns-query
*.com.cn = server:https://dns.alidns.com/dns-query
```

### 为什么必须做这个拆分

ControlD 是 Anycast，会就近调度。你在东南亚时，DNS 出口落在新加坡 Datacamp。用它解析国内域名，拿到的是境外 CDN 节点。实测对比：

| 域名 | ControlD 返回 | 阿里 DoH 返回 |
|---|---|---|
| `www.taobao.com` | `163.181.81.62`（SG） | `42.101.76.224`（CN） |
| `www.jd.com` | `138.113.53.41`（SG） | `115.231.223.3`（CN） |
| `www.bilibili.com` | `164.52.1.59`（SG） | `139.159.241.37`（CN） |
| `www.qq.com` | `43.169.32.67`（SG） | `14.152.80.169`（CN） |

全部走 ControlD 的话，淘宝、京东、B站 都会把 CDN 调度到新加坡——视频卡顿、图片慢、支付偶发超时。这就是 `[Host]` 那一行存在的理由。

### `[Host]` 一举两得

`[Host]` 的匹配发生在 DNS 解析之前，所以这一行同时完成两件事：把国内域名交给阿里 DoH 解析（拿到国内 CDN），且命中 `[Host]` 的域名天然返回真实 IP（不走 Fake-IP）。

### 语法注意

`[Host]` **不支持 `DOMAIN-SUFFIX`**，只支持通配符 `*` / `?`，且是对整个主机名做字符串匹配。所以补漏要写 `*.com.cn`，不能写 `DOMAIN-SUFFIX,com.cn`。`*.com.cn` 不会误伤 `foo.com.cn.evil.com`，因为整串必须以上述后缀结尾。

`direct.txt` 含 `.cn`，但不含 `.com.cn` 这类二级后缀，`www.icbc.com.cn` 这类站点靠 `*.com.cn` 兜住。

### 关于「DNS 泄露」检测

browserleaks、IPPure 这类工具的判定标准是：DNS resolver 国家是否与 HTTP egress 国家一致。回国配置天然不满足——国内域名必须用国内 DNS，海外域名用海外 DNS，resolver 必然跨多个国家。

**这种红字不是安全问题**，你的真实 ISP DNS 没被泄漏（都是公网 DoH）。真正该关心的是国内域名有没有解析到国内 CDN，用 `[Host]` 拆开就能保证。

### 广告拦截的两层

| 层 | 位置 | 作用 |
|---|---|---|
| DNS 层 | ControlD Hagezi Pro | 命中返回 `0.0.0.0`，省掉一次连接 |
| 规则层 | `DOMAIN-SET,reject.txt,REJECT-TINYGIF,pre-matching` | 拦住 DNS 层漏掉的、直连 IP 的广告 |

两层叠加略增匹配开销，但 `pre-matching` 在 iOS 上代价很低。只想留一层就删掉规则层那一行。

```ini
[Host]
DOMAIN-SET:https://.../direct.txt = server:https://dns.alidns.com/dns-query, https://doh.pub/dns-query
```

`[Host]` 条目的匹配发生在 DNS 解析之前，所以对国内域名来说，它既指定了解析服务器、又天然返回真实 IP——一举两得，这也是 Surge 下实现「真实 IP 分流」最干净的方式。

`always-real-ip` 里只列了需要单独豁免的域名（苹果推送、局域网、游戏 NAT、微信等）。

## 五、部署步骤

1. **填节点**：编辑 `[Proxy]` 段，替换示例节点。
2. **命名规范**：策略组靠正则筛选。
   - 回国节点须含 `CN-`、`回国` 或 `国内`
   - 海外节点须含 `OV-`、`海外`、`HK`、`JP`、`SG`、`TW`
   - 美国节点须含 `US-` 或 `美国`（`OV-US-01` 这种会被抓进海外组，需改名）
3. **导入**：Surge → 配置 → 从文件导入。
4. **验证分流**：打开淘宝，在请求列表确认命中 `🇨🇳 回国`。
5. **验证 DNS 拆分**：用 `dns.alidns.com` 与 ControlD 分别解析同一个国内域名，看返回 IP 是否不同（不同说明 `[Host]` 生效了）。也可以用 Surge 的 DNS 查询工具直接查 `www.taobao.com`，期望拿到 CN 段。

### 关于正则的写法

回国组的筛选参数长这样：

```ini
policy-regex-filter=^(?!(?i:.*(剩余|流量|到期|官网|过期)))(?i:.*(CN-|回国|国内)).*$
```

前半段是负向先行断言，用于排除机场订阅里常见的「剩余流量」「套餐到期」等干扰节点；后半段才是真正的匹配条件。

**必须写在同一个正则里**：Surge 的同名参数只能声明一次，写两次时后者会覆盖前者，前一个筛选条件会静默失效。

## 六、iOS 注意事项

| 限制 | 影响 | 应对 |
|---|---|---|
| `PROCESS-NAME` 仅 Mac 可用 | iOS 无法按 App 分流 | 本配置全部按域名/IP 分流 |
| 配置文件内规则超过 5000 条会告警 | 内存占用高 | 全部改用 `DOMAIN-SET`，索引紧凑 |
| 后台易被回收 | 频繁重连耗电 | 用 `[SSID Setting]` 按网络暂停 |

配置里所有规则都走 `DOMAIN-SET` / `RULE-SET`，没有直接写在内联规则里，正是为了避开 5000 条的内存告警。

## 七、排障

| 现象 | 可能原因 | 排查 |
|---|---|---|
| 国内网站打不开 | 回国组为空 | 检查节点命名是否匹配正则 |
| 策略组里看不到节点 | 正则写错或被覆盖 | 确认 `policy-regex-filter` 只出现一次 |
| 内容仍提示地区限制 | 节点落地不在大陆 | 换节点；确认 `[Host]` 映射生效 |
| 淘宝/银行 App 异常 | 拿到 Fake-IP | 确认 `[Host]` 的 `DOMAIN-SET` 行已加载 |
| 日志级别改不动 | 6.1.0+ 已移除配置项 | 到「更多 → 诊断设置」修改 |
| 国内站点解析到 SG/HK | `[Host]` 映射未生效或域名不在 direct.txt | 查 Surge DNS 日志；把域名加到 `[Host]` |
| 检测工具报 DNS 泄露 | resolver 国家与出口不同 | 回国配置的正常现象，见第四节 |
| 广告仍能打开 | 只留了一层拦截 | 确认 ControlD 与 `reject.txt` 都在 |

## 八、与 Stash 版的选择建议

| 你的情况 | 建议 |
|---|---|
| 已在用 Stash，配置稳定 | 继续用 Stash 版 |
| 需要按 App 分流、脚本改写 | Surge（Mac 上才有 `PROCESS-NAME`） |
| 追求规则加载速度与内存 | Surge 的 `DOMAIN-SET` 索引更高效 |
| 需要 tvOS / visionOS | 两者都支持，Stash 有 iCloud 配置同步 |

## 九、规则集来源

| 用途 | 资源 |
|---|---|
| 国内域名 | `Loyalsoldier/surge-rules` `direct.txt` |
| 中国 IP 段 | `Loyalsoldier/surge-rules` `cncidr.txt` |
| 海外代理域名 | `Loyalsoldier/surge-rules` `proxy.txt` |
| 苹果服务 | `Loyalsoldier/surge-rules` `apple.txt` |
| 广告拦截 | `Loyalsoldier/surge-rules` `reject.txt` |
| 局域网 | Surge 内置 `LAN` 规则集 |

均从 GitHub Raw 拉取，默认 24 小时更新。首次使用需要能访问 `raw.githubusercontent.com`；若网络受限，可把域名换成镜像地址（如 `cdn.jsdelivr.net`）。
