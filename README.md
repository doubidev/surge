# surge

海外 → 中国内地访问用的代理配置。两套实现，同一场景，**互不兼容，按客户端选一套**。

| 目录 | 客户端 | 说明 |
|---|---|---|
| [`surge6-cn-return/`](surge6-cn-return/) | Surge 6 (iOS / macOS / tvOS) | `surge.conf`，INI 分段格式 |
| [`stash-cn-return/`](stash-cn-return/) | Stash (iOS) | `config.yaml`，YAML 格式 |

## 场景

人在海外，需要访问淘宝、京东、12306、微信、国内银行等内地服务；其余流量保持本地直连，不牺牲海外日常体验。

- 不含国内流媒体（爱奇艺 / 腾讯视频 / B站 / 网易云）—— 需要专门的解锁节点，不在本仓库范围内。
- DNS 策略：真实 IP 分流，兼容性优先。

## 直接用

**Surge 6**

```
https://raw.githubusercontent.com/doubidev/surge/main/surge6-cn-return/surge.conf
```

**Stash**

```
https://raw.githubusercontent.com/doubidev/surge/main/stash-cn-return/config.yaml
```

导入后先改 `[Proxy]` / `proxies` 段的节点，再按命名规范调整。细节见各目录下的 README。

## 命名规范

策略组靠正则筛节点，名字不对就进不了组：

| 组 | 需含关键词 | 示例 |
|---|---|---|
| 回国 | `CN-` / `回国` / `国内` | `CN-上海-01` |
| 海外 | `OV-` / `海外` / `HK` / `JP` / `SG` / `TW` | `OV-HK-01` |
| 美国（仅 Surge 版） | `US-` / `美国` | `US-LA-01` |

## 更新

`surge.conf` 首行带 `#!MANAGED-CONFIG interval=86400`，Surge 会每天拉一次本仓库的这份文件。**改动并 push 后，客户端次日自动生效**；Stash 版需在 App 内手动更新配置。

## 关于节点

仓库里 `[Proxy]` / `proxies` 段的节点全部是占位示例（`127.0.0.1`），不含任何真实订阅信息。请自行填入，不要把订阅链接提交上来。
