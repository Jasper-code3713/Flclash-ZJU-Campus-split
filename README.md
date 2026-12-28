# FlClash 浙大校园网分流模板

一套给 **FlClash / Mihomo** 用的分流配置：代理常驻，国内网站与浙大校内直连，Google / Gemini / OpenAI / Claude / GitHub 等国外站点默认走自建 VLESS + Reality 节点，并配合 ZJUConnect 在离校时访问校园内网。


## 文件

| 文件 | 说明 |
| --- | --- |
| `clash-zju-campus.yaml` | FlClash / Mihomo 分流配置模板 |
| `zju-connect.config.example.toml` | ZJUConnect 配置模板（校外访问内网资源用） |

## 需替换的占位符

编辑 `clash-zju-campus.yaml`，把以下占位符换成自己的值：

| 占位符 | 含义 |
| --- | --- |
| `<SERVER_IP>` | 代理节点公网 IP |
| `<VLESS_UUID>` | VLESS 用户 UUID |
| `<REALITY_PUBLIC_KEY>` | Reality 公钥 |
| `<REALITY_SHORT_ID>` | Reality shortId |

如果只想借用规则和 DNS 部分，也可以保留自己的 `proxies`，只写 `proxy-groups` / `rules` / `dns` 三段。

## 工作方式

- **代理常驻**：在 FlClash 中开启 TUN（虚拟网卡）与规则模式，由内核统一接管流量，再按规则分流。
- **国外默认代理**：Google 系（含 Gemini）、OpenAI、Claude、GitHub 域名显式进 `PROXY` 组，`geosite:geolocation-!cn` 兜底；`MATCH,PROXY` 接住其余流量。
- **国内直连**：`GEOSITE,cn` 与 `GEOIP,CN` 走 `DIRECT`，不消耗节点流量。
- **校园内网**：`zju.edu.cn` 域名走单独的 `ZJU` 组，默认 `DIRECT`；`rvpn.zju.edu.cn` 与 `zjuam.zju.edu.cn` 固定直连，避免 ZJUConnect 的隧道/登录流量被再次代理形成环路。
- **DNS 分流**：
  - `+.zju.edu.cn` 只查询浙大校内 DNS（`10.10.0.21` / `10.10.2.21`），避免 DoH 并发抢答返回公网 IP 导致校内访问失败；校外由 ZJU-Connect 的 SOCKS5 远端解析；
  - 国外域名通过 `geosite:geolocation-!cn` 走加密 DoH（`1.1.1.1` / `8.8.8.8`，经代理由远端解析）；
  - 使用 `fake-ip`，并让浙大域名也走 fake-ip，以便域名规则准确命中 `ZJU` 组。

## 校内 / 校外使用方式

### 校内

1. 导入 `clash-zju-campus.yaml`（替换好占位符）。
2. `PROXY` 组选择代理节点，`ZJU` 组选择 `DIRECT`。
3. FlClash 开启 TUN + 规则模式即可。ZJUConnect 不用启动。

### 校外

1. 按 `zju-connect.config.example.toml` 配置 `config.toml`，启动 ZJUConnect；确认其本地 SOCKS5 监听 `127.0.0.1:1080`。
   - 密码建议创建环境变量 `ZJU_CONNECT_PASSWORD` 提供，以免写入文件泄露
   - 浙大 RVPN 已切到 `atrust` 协议；首次登录可能需要图形验证码 / 短信二次验证。
2. FlClash 里把 `ZJU` 组切到 `ZJU-Connect`。
3. 返回校内时切回 `DIRECT`，关闭 ZJUConnect。

> 注意：ZJUConnect 不要开 TUN 模式，只开本地 SOCKS5，避免和 FlClash 的 TUN 冲突。

## 验证

```powershell
powershell中键入
curl.exe -s -x http://127.0.0.1:7890 https://ifconfig.me
# 国外出口应是你的节点 IP
curl.exe -s -x http://127.0.0.1:7890 https://myip.ipip.net
# 国内站应显示本地运营商 IP (联通/CERNET)
```

## 说明

- 规则顺序：显式国外域名必须排在国内规则之前，否则会被 `geosite:cn` 或 `MATCH` 先捕获。
- 若你所在网络没有浙大校内 DNS（例如校外直连），可把 `+.zju.edu.cn` 的两个 `10.10.x.x` 换成 DoH（`https://doh.pub/dns-query` / `https://dns.alidns.com/dns-query`），或者改用 ZJU-Connect。
- 本仓库仅提供配置模板，请使用用户自己的账号密码；请在遵守当地法律法规与学校网络管理规定的前提下使用。
