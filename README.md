# residential-dual-exit-rules

面向 **住宅家宽 IP + 高并发机房 IP 双出口** 架构的精准分流规则集与脱敏配置模板，适用于 **FlClash / Mihomo (Clash Meta)** 与 **Shadowrocket (iPhone)**。

## 为什么需要双出口精准分流？

商用静态住宅 IP / 住宅 SOCKS5 出口通常存在 **单账号并发连接上限**（常见约 `75–80` 条并发）。在桌面端（如 FlClash）开启浏览器多标签、IDE 后台遥测、软件更新、海外 DoH DNS 与 `MATCH` 全量兜底时，极易打满住宅出口连接槽并触发 SOCKS5 拒连（如 `socks5: request rejected, code=48`），导致“手机端很稳、电脑端家宽频繁卡死或超时”。

本项目的核心思路是**把宝贵的住宅家宽并发额度留给真正看重 IP 纯净度的流量，把其余高并发/大流量全部卸荷到无并发上限的机房出口**：

| 流量分类 | 路由去向 | 设计目的 |
| --- | --- | --- |
| **高风控 / 高质量白名单**（AI、云端 IDE、Google、YouTube、社媒、流媒体、验证码） | **住宅家宽**（`节点选择` / `住宅自动`） | 保障纯净住宅出口，避免降智、风控封号或人机验证死循环 |
| **60 个主流 IP / 纯净度 / 欺诈分 / 泄漏检测站** | **住宅家宽** | 在线检测真实住宅出口纯净度、ASN 与风险分 |
| **海外 DoH DNS、GitHub 下载、金融/支付、长尾 `MATCH` 兜底** | **高并发机房**（`机房`） | 彻底卸掉后台遥测、大文件下载与 DNS 并发压力 |
| **高频广告与追踪域名** | **独立 `广告拦截` 策略组** | Clash 默认 `REJECT`，遇误拦可一键切 `机房` 放行；iPhone 特供默认 `机房`（不拦截） |
| **WebRTC / STUN** | **`REJECT`** | 防止 WebRTC 探测泄漏真实源 IP |
| **国内域名、局域网/Tailscale CGNAT、苹果国内 CDN、`GEOIP,CN`** | **`DIRECT`** | 国内直连低延迟，兼容 Tailscale 等组网地址段 |

## 仓库目录结构

```text
residential-dual-exit-rules/
├── README.md
├── LICENSE
├── rules/                                # Mihomo/Clash classical 格式规则集（可直接 rule-providers 引用）
│   ├── residential-high-trust.yaml       # 160 条：AI / IDE / Google / YouTube / 社媒 / 流媒体 / 高风控电商与验证码
│   ├── ip-check.yaml                     # 60 条：IP 查询、纯净度、欺诈分、匿名度、DNS/WebRTC/指纹泄漏检测站
│   ├── datacenter-offload.yaml           # 32 条：GitHub 下载、金融支付、交易所客户端、政府站点等机房卸荷
│   ├── ad-tracking.yaml                  # 9 条：高频广告与追踪域名（挂在独立「广告拦截」策略组）
│   ├── webrtc-block.yaml                 # 3 条：WebRTC / STUN 端口与关键字拦截
│   ├── apple-services.yaml               # 5 条：Apple 核心服务（供 Clash 端独立 Apple 组）
│   ├── apple-privacy-reject.yaml         # 8 条：iPhone 特供 Apple ID / iCloud 防关联拦截
│   └── direct-cn.yaml                    # 218 条：国内直连、局域网、Tailscale CGNAT 与苹果国内 CDN
└── templates/                            # 完全脱敏的开箱即用配置模板（仅含 RFC 5737 占位节点）
    ├── clash-dual-exit.yaml              # FlClash / Mihomo 完整双出口模板（内联全量规则）
    ├── clash-rule-providers.yaml         # FlClash / Mihomo 轻量级远程 rule-providers 接入模板
    └── shadowrocket-iphone.yaml          # Shadowrocket iPhone 特供模板（无 dns 块、广告组默认不拦截）
```

## 快速上手

### 方式一：使用远程 `rule-providers`（推荐，可自动同步更新）

参考 [templates/clash-rule-providers.yaml](templates/clash-rule-providers.yaml)，将其中的 `proxies` 占位节点替换为你的住宅节点与机房节点即可。规则会按天自动从 GitHub Raw 同步：

```yaml
rule-providers:
  ip-check:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/jiuhuweisi-maker/residential-dual-exit-rules/main/rules/ip-check.yaml"
    path: ./ruleset/ip-check.yaml
    interval: 86400
  residential-high-trust:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/jiuhuweisi-maker/residential-dual-exit-rules/main/rules/residential-high-trust.yaml"
    path: ./ruleset/residential-high-trust.yaml
    interval: 86400
```

### 方式二：使用完整内联模板

- **电脑 / 安卓（FlClash / Mihomo）**：下载 [templates/clash-dual-exit.yaml](templates/clash-dual-exit.yaml)，替换 `proxies` 区块中你自己的节点参数。
- **iPhone（Shadowrocket 特供）**：下载 [templates/shadowrocket-iphone.yaml](templates/shadowrocket-iphone.yaml)，替换 `proxies` 区块节点参数。
  - `广告拦截` 策略组默认第一项为 `机房`（默认不拦截广告且不占用家宽并发），需要时可在小火箭中手动切换为 `REJECT`。
  - 顶部保留了 8 条 Apple ID / iCloud 防关联 `REJECT` 规则，如普通日常机需要正常使用 iCloud 同步，可自行删去这 8 条或改用标准 Clash 模板。

## 推荐客户端最佳实践

1. **桌面端关闭 `tcp-concurrent`（TCP 并发）**：FlClash 等客户端默认可能开启并发竞速，会成倍放大住宅出口连接数；建议设为 `false`。
2. **故障转移组采用 TCP 优先、HY2 垫底**：在部分移动/蜂窝网络环境下，长时间高频 UDP 容易触发跨境 UDP QoS 黑洞；将 VLESS-Reality 等 TCP 节点放在 `fallback` 前列、Hysteria2 放在末尾可显著提升稳定性。
3. **自建管理面板/跳板机直连**：如果你有自建订阅源或面板域名，请在 `rules:` 顶部补充 `DOMAIN,your-panel.example.com,DIRECT` 与对应 VPS `IP-CIDR,x.x.x.x/32,DIRECT`，避免回环或被上游风控拒绝。

## 安全与声明

- 本仓库所有模板均经过脱敏处理，**不包含**任何真实服务器 IP、域名、UUID、密码或密钥。
- 本项目仅提供网络代理客户端的分流规则与配置结构参考，请遵守所在地区法律法规。

## License

[MIT License](LICENSE)
