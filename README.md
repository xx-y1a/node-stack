# node-stack

一套自用节点搭建流程的整理：便宜 VPS 双协议节点 + frp 家宽中转 + URnetwork 住宅出口钉住 + 订阅自托管。全部是实操向文档和脱敏配置模板，照着做就能复现。

## 架构总览

```
                        ┌─────────────────────────────┐
                        │  便宜 VPS（任意商家，年付）   │
   手机 / 电脑客户端 ───▶ │  Xray VLESS+REALITY (TCP)   │──▶ 互联网（机房出口）
   (Clash / 小火箭)     │  Hysteria2 (UDP)            │
                        │  frps 中转端                │──┐
                        │  订阅文件 (Caddy HTTPS)     │  │
                        └─────────────────────────────┘  │
                                                           ▼
                        ┌─────────────────────────────┐
                        │  朋友家电脑 (frpc 主动外连)  │──▶ 互联网（真家宽出口）
                        └─────────────────────────────┘

   URnetwork 钉住的住户节点 ──(HTTPS 代理, 可链式挂 VPS 前置)──▶ 互联网（住宅出口）
```

三条出口互补：

| 出口 | 特点 | 适合 |
|---|---|---|
| VPS 机房 | 稳定、快、IP 固定 | 日常主力、兜底 |
| frp 家宽中转 | 真住宅 IP、单户 | 对 IP 类型敏感的服务 |
| URnetwork 钉住 | 住宅 IP、可多地区多户 | 地区多样性、备份池 |

## 目录

- [docs/01-vps-node.md](docs/01-vps-node.md) — VPS 上搭 Xray VLESS+REALITY + Hysteria2 双协议
- [docs/02-frp-home-relay.md](docs/02-frp-home-relay.md) — frp 把朋友家宽带出口中转出来
- [docs/03-urnetwork-pinning.md](docs/03-urnetwork-pinning.md) — URnetwork 按 client_id 钉住单个住户 + 纯净度验收
- [docs/04-subscription.md](docs/04-subscription.md) — Clash / Shadowrocket 订阅自托管与链式代理
- [configs/](configs/) — 全部脱敏模板，占位符 `YOUR_XXX` 替换成自己的值

## 快速开始

1. 买一台任意便宜 VPS（1 核 1G 够用，年付几十到一百多人民币的档位即可），装 Ubuntu 24.04。
2. 按 [01](docs/01-vps-node.md) 搭双协议节点，客户端导入验证。
3. 有海外朋友愿意共享家宽的，按 [02](docs/02-frp-home-relay.md) 做中转。
4. 想多地区住宅出口的，按 [03](docs/03-urnetwork-pinning.md) 钉 URnetwork 住户。
5. 节点多了用 [04](docs/04-subscription.md) 统一成订阅，改一处全端同步。

## 安全红线（先读）

- 所有密钥、UUID、密码、令牌只存在服务器和本地私密文件里，**绝不进 git、绝不发聊天**。本仓库 `.gitignore` 已默认屏蔽常见敏感文件，但提交前仍要自己 `git diff` 检查。
- 配置模板里的 `YOUR_XXX` 全部替换后再用；替换后的真实配置不要提交回仓库。
- 订阅链接本身等于密码：令牌路径要够长够随机，泄露了立刻换令牌。
- 朋友家宽中转必须取得朋友本人明确同意，并讲清流量会经过他家网络。

## 免责声明

本项目仅供个人学习与自用研究。使用者须自行遵守所在国家/地区的法律法规，以及 VPS 商家、URnetwork 等服务商的服务条款（ToS）；部分商家禁止代理类用途，购买前请确认。因使用本项目产生的任何后果由使用者自行承担。
