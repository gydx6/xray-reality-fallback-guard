# 降低 Xray REALITY 回落滥用风险（Cloudflare / 共享 CDN）

*Mitigate Xray REALITY Cloudflare / shared-CDN fallback abuse with a local NGINX Stream SNI allowlist. Keep existing client settings.*

[跳到 Agent Notes｜在已有节点上怎么做](#agent-notes)

## 为什么要做这份指南

2026 年 11 月 22 日，DMIT 发布安全通报，确认少数客户的云服务器被用来转发僵尸网络的控制指令。11 月 24 日，DMIT 暂停了受影响的服务，并通过工单通知客户。对服务器管理员来说，这意味着即使自己的代理账号没有泄露，配置里的对外转发也可能带来滥用投诉和停机。 [DMIT 官方安全通报](https://dmit.news/2026-11-22-security-risk-compliance-notice-mitigating-proxy-application)

这和日常部署 Xray 有什么关系？REALITY 收到一条没通过代理认证的连接时，可以把它交给预先指定的 HTTPS 站点处理，这就叫**回落**。公开部署项目 `xray-xhttp-relay` 的默认示例就用了 `www.cloudflare.com`。Cloudflare 的共享入口同时服务多个网站，Xray 官方文档也提醒过，把这样的入口设为回落目标，可能让自己的服务器替未认证的连接向外转发流量。这个风险取决于服务器的配置，换一家云厂商也需要检查。 [公开部署示例](https://github.com/superchaospc/xray-xhttp-relay/blob/main/README.md) · [Xray REALITY 官方文档](https://xtls.github.io/en/config/transports/reality.html)

社区已经有几种处理方式。例如，`VPS-Optimize` 支持按 SNI 过滤，也就是检查连接开头报出的站名，只放行允许的名称。它还支持给回落流量限速。`sing-box` 的 GitHub 也有人提出，把握手所用的站点和未认证连接的回落去向分开配置，让管理员能单独控制对外回落。 [VPS-Optimize 防护文档](https://chunlion.github.io/VPS-Optimize/en/docs/443-single-entry#sni-filtering-and-reality-fallback-protection) · [sing-box 社区讨论](https://github.com/SagerNet/sing-box/issues/4482)

**这份指南记录的是，怎样给一个已经在用的 Xray 节点加上过滤，同时沿用现有客户端配置。** 我们最初用 Xray 的 `dokodemo-door` 开了一个本机入口，靠 `sniffing` 从握手开场消息 `ClientHello` 里读站名。在 **Xray 26.2.6** 上，抓到过一条正常握手分两段到达。入口收到第一段后不到 1 毫秒就关闭了连接，剩余数据约 1 毫秒后才到。两段拼起来，报的正是允许的 `www.cloudflare.com`。该版本的 200 毫秒是读取预算，代码可以提前结束。抓包确认了断开顺序，具体命中了哪条退出分支仍未确定。 [Xray 26.2.6 TLS 识别源码](https://github.com/XTLS/Xray-core/blob/v26.2.6/common/protocol/tls/sniff.go#L127-L149) · [读取预算与退出条件](https://github.com/XTLS/Xray-core/blob/v26.2.6/app/dispatcher/default.go#L377-L421)

后来我们把这一步交给本机 NGINX Stream。开场消息分段到达时，NGINX 可以在限定时间内继续接收，读出站名再决定是否转发。 [NGINX `ssl_preread` 文档](https://nginx.org/en/docs/stream/ngx_stream_ssl_preread_module.html)

## 正常接入和未认证连接分别走哪条路

假设你用 v2rayN 打开 `github.com`。需要新建代理连接时，v2rayN 先连到 Xray 的公网 `443`，在握手里报 `www.cloudflare.com`。在本例使用的 REALITY 版本里，Xray 在握手期间会联系预设的 HTTPS 目标。加上这层过滤后，这条握手连接先交给本机 NGINX。 [本例所用 REALITY 提交的握手源码](https://github.com/XTLS/REALITY/blob/e4eec4520535/tls.go#L154-L200)

```mermaid
flowchart TD
    A["正常客户端<br/>报 www.cloudflare.com，带代理凭据"] --> X["同一个公网 TCP 443<br/>Xray REALITY"]
    B["外部未认证连接<br/>可能报其他站名，也可能报允许的站名"] --> X
    X -->|"握手期间联系预设目标"| N["本机 NGINX Stream<br/>读取握手里的 SNI"]
    N -->|"命中允许的站名"| H["固定的 Cloudflare HTTPS 地址"]
    N -->|"其他站名、缺少站名或超时"| D["在本机关闭连接"]
    X -->|"握手完成且代理认证通过"| R["Xray 按原有规则选择出口"]
    R --> G["访问 github.com"]
```

**站名检查和代理认证是两道判断。** NGINX 根据站名决定握手连接能否去固定的 Cloudflare 地址，所以正常接入也会留下 NGINX 放行记录。外部未认证连接报其他站名时会被关掉。它报同一个 `www.cloudflare.com` 时，也可以到达固定的 Cloudflare 地址。要让 Xray 代理访问 `github.com`，还要通过 Xray 的身份验证。

## 什么时候选这套方案

- **节点已经在用，希望沿用各设备的配置。** 可以保留原站名，在服务器内部给共享 CDN 回落加白名单。
- **可以控制回落站点，也方便协调客户端更新。** 可以用自有域名和符合当前 REALITY 版本要求的本机静态 HTTPS 页面，让回落在本机结束。换成非共享的外部 HTTPS 目标也可以缩小转发范围，但回落流量仍会离开服务器。

## 验证结果

| 检查项 | 观察结果 |
| --- | --- |
| 正常握手分两段到达 | 在隔离环境中，两段相隔 **300 毫秒**。NGINX 等第二段到齐后，将握手数据原样交给本机模拟上游。 |
| 其他站名、缺少站名或握手未发齐 | 连接都被关闭，模拟上游没有收到连接。未发齐的样本在约 **1 秒**后关闭。 |
| 整机重启 | NGINX 先启动，Xray 随后恢复接入。日志里能看到正常认证和原有专用出口继续被使用。 |
| 重启初期的超时 | 同一公网出口有 **17 条**连接等到约 1 秒仍未读出站名。随后同一出口继续正常接入。仅凭这些日志，无法确定连接来自哪台设备，也无法确认是否有误伤。 |

本例的 **1 秒是预读上限**。NGINX 一读出站名就继续处理。只有迟迟没发齐的连接会等到上限。现有记录没有启用前后的延迟对照，新增的握手耗时尚未量化。 [NGINX 预读超时](https://nginx.org/en/docs/stream/ngx_stream_core_module.html#preread_timeout)

## Agent Notes

### 1. 只读确认节点是否适用

核对运行中的 Xray 版本、服务实际读取的配置、监听公网端口的进程，以及 REALITY 的回落目标 `target`（部分旧版本用 `dest`）。确认目标是否为共享 CDN，盘点现有客户端实际使用的 SNI，并记录认证后的出站规则，作为上线后核对的基准。 [Xray REALITY 配置](https://xtls.github.io/en/config/transports/reality.html)

### 2. 准备本机入口和回退命令

将以下两个字段合并到现有的 `streamSettings.realitySettings`。`xver: 2` 让 Xray 在本机转接时，随连接传递原始来源 IP 和端口，便于 NGINX 记录。

```json
{
  "target": "127.0.0.1:14444",
  "xver": 2
}
```

下方骨架取自验收过的 NGINX 配置。`example.com` 和 `203.0.113.10:443` 是示例，部署时换成已确认的允许站名和固定 HTTPS 地址。先确认 NGINX 已加载 `stream` 和 `ssl_preread` 所需模块。

```nginx
stream {
    map $ssl_preread_server_name $fallback_upstream {
        example.com 203.0.113.10:443;
        default "";
    }

    server {
        listen 127.0.0.1:14444 proxy_protocol;
        proxy_protocol_timeout 1s;
        ssl_preread on;
        preread_timeout 1s;
        preread_buffer_size 32k;
        proxy_protocol off;
        proxy_pass $fallback_upstream;
    }
}
```

`listen` 上的 `proxy_protocol` 用于**接收** Xray 送来的来源信息。`proxy_protocol off` 控制**发往上游**的连接，使 HTTPS 上游收到原始握手数据。`default ""` 让未命中名单的连接在选择上游时结束。验收使用的 NGINX 版本在这个分支可能记录 `no host in upstream`。 [NGINX 监听与预读](https://nginx.org/en/docs/stream/ngx_stream_core_module.html) · [NGINX 上游 PROXY 协议](https://nginx.org/en/docs/stream/ngx_stream_proxy_module.html#proxy_protocol) · [NGINX 1.22.1 上游选择源码](https://github.com/nginx/nginx/blob/release-1.22.1/src/stream/ngx_stream_proxy_module.c#L423-L429)

配置日志记录带时区的时间、来源 IP 和端口、SNI、实际选中的上游及会话耗时。核对系统级路由和透明代理会把 NGINX 的连接送到哪个出口。保存此前可用的回落目标和对应的 `xver`，准备一条能在云厂商网页控制台执行的回退命令，避免回退时覆盖其他路由改动。

### 3. 在隔离环境验收，再由管理员切换

用部署所用的二进制，在隔离环境对配置副本执行 `nginx -t` 和 `xray run -test`。用本机模拟上游验证允许站名的分段握手能原样通过，并确认其他站名、缺少站名和超时样本都没有建立上游连接。顺手核对日志是否正确记录了 PROXY 协议传来的来源信息。

在获授权的维护窗口，先确认 NGINX 在预期的本机地址监听，再由管理员切换 Xray。若需要重启 Xray，给已有连接的短暂中断留出时间。配置开机自启时，也要确认整机重启后 NGINX 先就绪。

### 4. 对照日志，再决定调参或回退

用**来源 IP、来源端口和带时区的时间**对照 NGINX 与 Xray 日志。NGINX 日志用来查站名检查和回落上游，Xray 接入日志用来查认证结果和实际代理出口。共用同一个公网 IP 的设备需要客户端侧证据才能区分。

如果证据显示正常客户端反复因为握手数据晚到而触及 **1 秒**上限，可以先在隔离环境试 **3 秒**，仍有需要再评估 **5 秒**。握手先到齐就先处理，放宽上限主要会让未发齐的连接占用资源更久。一次重启期间集中出现的空站名记录，单独无法判断是否需要调参。

如果切换影响正常接入，用网页控制台执行准备好的回退命令，恢复此前验证过的回落目标及对应的 `xver`。确认 Xray 已恢复接入后，再停用本机 NGINX 入口。
