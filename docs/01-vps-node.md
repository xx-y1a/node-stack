# 01 · VPS 双协议节点（Xray VLESS+REALITY + Hysteria2）

在一台便宜 VPS 上同时跑两个协议，互为备份：

- **VLESS + REALITY（TCP 443）**：伪装成访问真实网站的 TLS 流量，抗封锁强，TCP 在各种网络下都能通。
- **Hysteria2（UDP 443）**：基于 QUIC，弱网/高延迟下速度明显更好，但 UDP 被拦的网络（如很多校园 WiFi）用不了。

两个协议共用 443 端口号（一个 TCP、一个 UDP）不冲突。

## 前置

- 一台 VPS：1 核 / 1G 内存足够，年付档位任意；系统 Ubuntu 24.04（Debian 亦可）。
- SSH 密钥登录，关掉密码登录。
- 防火墙放行：TCP 443、UDP 443、SSH 端口。商家面板若有云防火墙也要同步放行。

## 端口规划示例

| 用途 | 协议 | 端口 |
|---|---|---|
| Xray VLESS+REALITY | TCP | 443 |
| Hysteria2 | UDP | 443（可再加一个备用 UDP 端口） |
| frps（见 02） | TCP | 7000 |
| 订阅 HTTPS（见 04） | TCP | 8443 |
| TCP 伪装备用节点（见下） | TCP | 8443 或 2053 等 |

## 安装 Xray

用官方安装脚本（Xray-core 项目提供），装完是 systemd 服务 `xray`：

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

生成 REALITY 密钥对和 UUID：

```bash
xray x25519        # 输出 Private key / Public key，私钥只进服务端配置
cat /proc/sys/kernel/random/uuid
```

服务端配置见 [configs/xray-server.json](../configs/xray-server.json)，要点：

- `dest` / `serverNames` 选一个真实存在、支持 TLS 1.3 + H2、且不在本机 IP 段的网站做伪装目标（示例用 `www.apple.com`，可换其他大站）。
- `privateKey` 填上一步的私钥，`shortIds` 填一个随机短 ID（`openssl rand -hex 4`）。
- 客户端需要：UUID、公钥（publicKey）、shortId、SNI（= serverNames 之一）、flow=`xtls-rprx-vision`。

```bash
systemctl enable --now xray
systemctl status xray
```

## 安装 Hysteria2

官方脚本：

```bash
bash <(curl -fsSL https://get.hy2.sh/)
```

服务端配置见 [configs/hysteria2-server.yaml](../configs/hysteria2-server.yaml)，要点：

- 需要一张 TLS 证书：有域名用 ACME 自动签；没有域名可用自签证书，客户端开 `skip-cert-verify`（安全性打折，能上域名尽量上）。
- `auth.password` 设强随机密码，只进服务端和客户端配置。
- 可选 `masquerade` 把非代理流量伪装成普通网站。

```bash
systemctl enable --now hysteria-server
```

## 客户端导入要点

- Clash（mihomo 内核）/ Shadowrocket / v2rayN 都支持 VLESS+REALITY 与 Hysteria2，参数逐项对照服务端配置填，不要手抄错公钥和 shortId。
- 导入后先验证出口：选中节点打开 ip 查询站，确认出口 IP = VPS 的 IP、地区正确。
- 测速徽标不可全信：某些客户端的延迟测试方式和真实流量路径不同，徽标超时但实际能用的情况很常见，以真实打开网页为准。

## 校园网 / 公司网拦 UDP 时的备用

很多校园 WiFi 拦 UDP 和高端口 TCP，Hysteria2 会直接死，REALITY 的 443 TCP 通常能活。还不行就加一条 **TCP+TLS 伪装节点**（如 VLESS+WS+TLS 或 Trojan，走 443/8443 并挂在真实域名和 Caddy 反代后面），外观看就是普通 HTTPS 网站。这条线速度一般，但胜在几乎任何网络都能连，适合当「保命线」再链式挂其他节点（见 04 的链式代理）。

## 运维习惯

- 两个服务都 `systemctl enable` 自启，重启后逐个验证监听端口。
- 密钥文件权限 600；改配置前先备份，改完 `xray run -test -config ...` 校验再重启。
- 流量/带宽看商家面板，月流量小的套餐注意别跑大下载。
