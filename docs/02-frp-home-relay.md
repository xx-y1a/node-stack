# 02 · frp 家宽中转（朋友家真宽带出口）

目标：流量最终从朋友家的住宅宽带出去，出口是真家宽 IP；你这边只连自己的 VPS，不需要朋友家有公网 IP 或做端口转发。

原理：朋友电脑上的 frpc **主动外连** VPS 上的 frps，把朋友本机的一个 SOCKS5 代理入口「挂」到 VPS 的某个端口上。你连 VPS 的这个端口，流量经隧道到朋友电脑，再从他家宽带出去。

```
你 ──▶ VPS:YOUR_RELAY_PORT ──(frp 隧道)──▶ 朋友电脑 SOCKS5 ──▶ 朋友家宽带 ──▶ 互联网
```

前提：朋友本人明确同意，并理解你的流量会经过他家网络、出口 IP 是他家的。

## 服务端（VPS 上 frps）

配置见 [configs/frps.toml](../configs/frps.toml)：

- `bindPort` 隧道监听端口（如 7000），防火墙放行。
- `auth.token` 强随机口令，frpc 必须带对才准连。
- systemd 自启，`Restart=always`。

## 客户端（朋友电脑 frpc）

配置见 [configs/frpc.toml](../configs/frpc.toml)：

- `serverAddr` = VPS 地址，`serverPort` = frps 端口，`auth.token` 与服务端一致。
- 一条 tcp 代理：`localIP/localPort` 指向朋友本机 SOCKS5（如本机 xray/sing-box 开的 10808），`remotePort` 是挂到 VPS 上的端口。
- **`loginFailExit = false` 必设**：否则 frpc 一次登录失败就永久退出，VPS 重启后隧道再也回不来。

朋友本机 SOCKS5 用任意轻量工具开即可（xray / sing-box 一个 socks 入站），只监听 127.0.0.1。

## 朋友端自启（Windows 示例）

给朋友的是「傻瓜包」：一个文件夹 + 双击安装脚本，目标是他什么都不用懂。

1. **任务计划开机自启**：`schtasks /create` 注册一个登录时运行的任务，拉起守护脚本。
2. **隐藏守护脚本**：一个 `.vbs`（或等价方式）隐藏窗口启动 frpc，进程崩了 5 秒后自动重启，循环守护。
3. **防睡眠**：笔记本合盖/闲置睡眠是隧道掉线的头号原因。安装脚本里用 `powercfg` 把「睡眠」设为从不，**插电（AC）和电池（DC）两套都要改**，只改插电的话拔电合盖照样睡。
4. **停止/卸载脚本**：临时停要先杀守护脚本再杀 frpc（只杀 frpc 会被守护拉回来）；彻底卸载 = 删任务计划 + 删文件夹 + 重启。
5. `.bat` 文件注意 CRLF 换行，LF 换行的 bat 在某些 Windows 上会执行错乱。
6. 首次运行 SmartScreen 可能拦截，指导文档里写明「更多信息 → 仍要运行」。

## fail-closed（掉线不泄露）

- 隧道断了就应该断网，**绝不能自动切回直连**泄露真实出口。客户端规则里把相关域名钉死走这条线、不设 fallback 到直连或其他机房出口。
- frp 本身天然 fail-closed：frpc 不在线时 VPS 上的 remotePort 无人应答，连接直接失败，不会绕路。

## 端口冲突坑

如果还要在 VPS 上做公网端口转发（socat 之类），转发**不要绑 0.0.0.0 的同号端口**——0.0.0.0 包含回环，会把 frp 隧道要绑的 127.0.0.1 同号端口占掉，隧道永远绑不上。转发只绑公网 IP，或错开端口号。

## 出口验证

1. VPS 上 `ss -tlnp` 确认 remotePort 在监听。
2. 本地经该端口走 SOCKS5 查出口 IP（curl 测 SOCKS5 用 `-x socks5h://user:pass@host:port` 形式，别用 `--socks5-hostname` + `-u`，对某些实现会假死）：

   ```bash
   curl -x socks5h://YOUR_USER:YOUR_PASS@YOUR_VPS:YOUR_RELAY_PORT https://ip.sb
   ```

   返回的应是朋友家的住宅 IP、地区与运营商对版。
3. 手机/电脑客户端选中该节点，打开 IP 查询站复核一遍再用。
